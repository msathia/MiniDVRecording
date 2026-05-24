# MiniDV Tape Digitization

Workflow for digitizing Sony MiniDV tapes on a Mac (M4 Max). Verified on Tape 1; repeat for Tapes 2–12.

## Hardware setup (once)

```
Sony Camcorder
    → Sony AV cable (yellow=video, red=audio R, white=audio L)
    → DIGITNOW USB device
    → USB hub
    → MacBook Pro
```

**Before every tape:**

- Rewind tape to beginning
- Set camcorder mode dial → **PLAY/EDIT**
- Volume → mid level

## Workflow overview

| Step | Task | Time | Your effort |
|------|------|------|-------------|
| 1 | Capture in QuickTime | 60–90 min | Press record, walk away |
| 2 | Merge parts (if needed) | ~2 min | One command |
| 3 | Find blue/blank screens | ~2 min | One command, note timestamps |
| 4 | Remove blue screens | ~15 min | One command, walk away |
| 5 | Color correct in Resolve | ~20 min | Optional |
| 6 | Export from Resolve | ~15 min | Click render, walk away |

**Total: ~2 hours | Active effort: ~20 minutes**

Replace `02` in filenames/commands with the current tape number.

---

## Step 1 — Capture in QuickTime

1. Open **QuickTime Player** → **File → New Movie Recording**
2. Click the **dropdown** next to the record button and set:
   - **Camera** → `USB Video`
   - **Microphone** → `USB Digital Audio`
   - **Quality** → `Maximum`
3. Press **Play** on the camcorder, then click **Record** in QuickTime
4. Let it run until the tape ends (blue screen = end of tape)
5. **Stop** → **File → Save**
6. Save to: `~/Movies/DV_Captures/`
7. Name: `tape_02_part1.mov`, `tape_02_part2.mov`, etc.

QuickTime may split long tapes into multiple parts. Raw `.mov` files are often 13–19 GB each — normal.

---

## Step 2 — Merge parts (Terminal)

Skip if QuickTime produced a single file.

```bash
echo "file '$HOME/Movies/DV_Captures/tape_02_part1.mov'
file '$HOME/Movies/DV_Captures/tape_02_part2.mov'
file '$HOME/Movies/DV_Captures/tape_02_part3.mov'" > ~/Movies/merge_list.txt

ffmpeg -f concat -safe 0 \
  -i ~/Movies/merge_list.txt \
  -c copy \
  -y ~/Movies/tape_02_merged.mp4
```

Fast join (no re-encode). Remove lines from the list if you have fewer parts.

---

## Step 3 — Find blue/blank screens

```bash
ffmpeg -i ~/Movies/tape_02_merged.mp4 \
  -vf "blackdetect=d=1.0:pic_th=0.98:pix_th=0.10" \
  -f null - 2>&1 | grep blackdetect
```

Example output:

```
black_start:0 black_end:11.68 black_duration:11.68
black_start:97.44 black_end:206.04 black_duration:108.6
black_start:486.32 black_end:502.4 black_duration:16.08
```

Write down every `black_start` and `black_end` for Step 4. Analysis only; no output file.

If detection misses blue sections, try `d=0.5` instead of `d=1.0`.

---

## Step 4 — Remove blue screens

Use **trim + concat** (keeps A/V in sync). Build one video and one audio segment per *content* stretch between blue screens.

**Tape 1 example** (4 blue sections → 5 segments):

```bash
ffmpeg -i ~/Movies/tape_02_merged.mp4 \
  -filter_complex "\
    [0:v]trim=start=11.68:end=97.44,setpts=PTS-STARTPTS[v1];\
    [0:v]trim=start=206.04:end=486.32,setpts=PTS-STARTPTS[v2];\
    [0:v]trim=start=502.4:end=1705.2,setpts=PTS-STARTPTS[v3];\
    [0:v]trim=start=1707.16,setpts=PTS-STARTPTS[v4];\
    [0:a]atrim=start=11.68:end=97.44,asetpts=PTS-STARTPTS[a1];\
    [0:a]atrim=start=206.04:end=486.32,asetpts=PTS-STARTPTS[a2];\
    [0:a]atrim=start=502.4:end=1705.2,asetpts=PTS-STARTPTS[a3];\
    [0:a]atrim=start=1707.16,asetpts=PTS-STARTPTS[a4];\
    [v1][v2][v3][v4]concat=n=4:v=1:a=0[outv];\
    [a1][a2][a3][a4]concat=n=4:v=0:a=1[outa]" \
  -map "[outv]" -map "[outa]" \
  -vcodec libx264 -crf 18 -preset slow \
  -acodec aac -ar 48000 -b:a 319k \
  -y ~/Movies/tape_02_clean.mp4
```

Preview: `open ~/Movies/tape_02_clean.mp4`

**Segment count:** N blue screens → N+1 segments → `concat=n=N+1` for both video and audio.

| Blue screens | Segments | concat `n=` |
|--------------|----------|-------------|
| 1 | 2 | 2 |
| 2 | 3 | 3 |
| 3 | 4 | 4 |
| 4 | 5 | 5 |

Use `-vcodec libx264` when filtering; do not use `-c:v copy` with trim filters.

---

## Step 5 — Color correct in DaVinci Resolve (optional)

Skip if the clean file already looks fine.

1. **File → New Project** → e.g. `Tape 02`
2. **File → Import → Media** → `tape_02_clean.mp4`
3. Drag to timeline → **Color** tab
4. **Color → Auto Color**, then tune if needed (e.g. Contrast 1.10, Saturation 55, lift shadows slightly)
5. **Deliver** tab → **Custom** preset (not YouTube)
   - Video: MP4, H.264, 8000 Kb/s
   - Audio: AAC, constant 319 Kb/s (not Linear PCM)
   - Output: `~/Movies/tape_02_FINAL.mp4`
6. **Add to Render Queue → Render All**

---

## Step 6 — Final file without Resolve

```bash
mv ~/Movies/tape_02_clean.mp4 ~/Movies/tape_02_FINAL.mp4
```

## File locations

| Stage | Path |
|-------|------|
| Raw QuickTime parts | `~/Movies/DV_Captures/tape_02_part*.mov` |
| Merged | `~/Movies/tape_02_merged.mp4` |
| After blue removal | `~/Movies/tape_02_clean.mp4` |
| **Final** | `~/Movies/tape_02_FINAL.mp4` |

## Cleanup after each tape

After verifying the FINAL file:

```bash
rm ~/Movies/tape_02_merged.mp4 ~/Movies/tape_02_clean.mp4
# Keep raw .mov until backed up (e.g. cloud storage)
```

## Lessons from Tape 1

| Avoid | Prefer |
|-------|--------|
| YouTube preset in Resolve | Custom preset |
| Linear PCM audio | AAC 319 Kb/s |
| Heavy `afftdn` (e.g. nf=-25) | Light (`nf=-20`) or skip |
| `-c:v copy` with filters | `libx264` CRF 18 |
| `select` filter for cuts | trim + concat |
| Chasing every tape hiss | Accept light hiss; heavy NR muffles voices |

## Audio notes

- DIGITNOW captures **96000 Hz mono**
- Resolve export **48000 Hz stereo** is expected
- Low background hiss on old MiniDV is normal; trim/concat keeps sync

## Troubleshooting

| Problem | Fix |
|---------|-----|
| QuickTime black screen | Camcorder in PLAY, tape actually playing |
| No audio | Check all three RCA plugs on DIGITNOW |
| Blue screens not detected | Lower `d=` in blackdetect (e.g. 0.5) |
| A/V out of sync after cut | Use trim/concat (Step 4), not select |
| Grrrr in export | Custom preset, not YouTube |
| Muffled voices | Re-export without heavy noise reduction |
| Output is .mov | Set Deliver format to MP4 |

## Tape tracking

| Tape | Captured | Merged | Blue screens | Resolve | Final | Done |
|------|----------|--------|--------------|---------|-------|------|
| 01 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 02 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| 03 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| 04 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| 05 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| 06 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| 07 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| 08 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| 09 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| 10 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| 11 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| 12 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
