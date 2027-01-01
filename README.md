# Pose Loop

Practise a yoga video one pose at a time. You mark where each pose starts and ends, then repeat it, slow it down, or rest after it.

There are two versions, made from the same code:

| | Laptop | Android phone |
|---|---|---|
| Open it | Double-click **Pose Loop.bat** | https://pavanyogi.github.io/pose-loop/ or its Home screen icon |
| Works without internet | Yes, except YouTube links | Yes, after the first visit, except YouTube links |
| Suggest with AI | Yes | No |
| My flows | Yes | Yes |
| Load from YouTube | Yes | Yes (the button says **YouTube**) |
| Where the video is | Stays in its own folder | Copied into the app, or played without a copy |

Your videos and pose lists are never uploaded to the website. **Suggest with AI** on the laptop sends parts of the video out (see section 6), and **Load from YouTube** plays the video from YouTube (see section 12).

> This repository holds the phone version only. The laptop files named below (`Pose Loop.bat`, `server.py`, `build_phone.py`) are not in it.

**Contents:** 1 Quick start · 2 The screen · 3 Practise · 4 Mark and edit poses · 5 The JSON file · 6 AI suggestions · 7 Phone · 8 Where things are saved · 9 Problems · 10 Files and updating · 11 My flows · 12 Load from YouTube

## 1. Quick start

**Laptop**
1. Double-click **Pose Loop.bat**. The browser opens http://127.0.0.1:8420. Keep the black window open while you practise; closing it stops the app.
2. Press **Open video**, or drop a video file on the page.
3. If you have a `.json` file for that video, press **Load copy** and choose it. If a list with tick boxes appears, press **Add … poses** under it (for example, **Add 101 poses**).
4. Click a pose. It plays and repeats.

**Phone**
1. Copy the video and its `.json` file to the phone.
2. Open the address above in Chrome. For an icon: **⋮** menu > **Add to Home screen**.
3. Tap **Open video**, choose the video, and wait for the copy to finish.
4. Tap **Load copy**, choose the `.json` file, then tap **Add … poses**.

MP4 (H.264) works best. YouTube and Instagram links do not work: the video must be a file.

## 2. The screen

- **Video:** click it to play or pause.
- **Name line:** the current pose, and the playing time on the right. Click the time to type another one.
- **Timeline:** one tile per pose. Yellow marks the current pose and the playing position. Click a tile to play that pose, or drag along the line under the tiles to move freely.
- **Buttons:** see section 3.
- **Pose list:** click a pose to play it, or **Edit** to change it.

In a long video the tiles are bigger and the timeline scrolls. **Whole timeline** and **Bigger tiles** switch between the two views.

On a phone held upright, **More** shows custom speed, marking and the timeline switch. Held sideways, the controls lie over the video and hide after 4 seconds of playing; tap the video to bring them back.

## 3. Practise

| Button | Key | What it does |
|---|---|---|
| Previous / Next | P / N | Goes to the pose before or after, in the order of the list |
| Play / Pause | Space | Pauses and goes on from the same place |
| Loop | L | On or off. Yellow while a pose is repeating |
| Stop | X | Pauses and goes back to the start of the pose |
| Auto pause (AP) | A | On or off. Pauses at the end of every pose |
| 0.5× to 1.25× | [ and ] | Speed. The keys change it by 0.05. **Custom speed** takes 0.25 to 3 |
| Playing time | T | Type a time to jump to |
| Full screen | F | Fills the screen |
| | ← / → | 5 seconds back or forward |

**Loop**
- Click a pose and it repeats, unless you turned Loop off.
- Turned off, the video plays on into the next poses.
- Turned on again, it repeats the pose you are in.
- Moving to another place on the timeline ends the repeat.

**Auto pause**

The video stops at the end of each pose. Rest as long as you like, then press **Next**. If you press **Play** instead:

| Loop | Play then |
|---|---|
| Yellow | Repeats the same pose and pauses at its end again |
| Not yellow | Goes on, and pauses at the end of the next pose |

If nothing is repeating while Auto pause is on, Loop switches itself off. Press Loop when you want repeats again.

**Typing a time**

| You type | It goes to |
|---|---|
| `45` | 45 seconds |
| `12:30` or `1230` | 12 min 30 sec |
| `1:05:30` or `10530` | 1 hr 5 min 30 sec |

Press Enter to jump, or Esc to cancel. If Loop was yellow, the pose at that time repeats.

## 4. Mark and edit poses

**While the video plays**
- **Mark start** (S) when a pose begins. Pressing it again ends that pose and starts the next.
- **Mark end** (E) ends the last one.

**Edit** on a pose changes its name and times. **−0.5** and **+0.5** move a time by half a second, and **Use now** takes the current moment. **Move up**, **Move down** and **Delete** are there too. On the laptop you can also drag the dots to change the order. **Sort by time** puts the list back in video order.

**Paste list** adds many at once. Write one pose per line, with its start time first. The end time is optional; without it, a pose ends where the next one starts.

```text
0:45 Cobra
1:10 - 1:40 Downward dog
1:02:15 Savasana
```

**Save copy** downloads the list, and your saved flows, as a `.json` file. **Load copy** brings one in.

## 5. The JSON file

A `.json` file is plain text that holds the pose list for one video. The video itself is not inside it. You can open and change it in Notepad.

There are two kinds, and **Load copy** accepts both.

### Saved copy

This is what **Save copy** makes, named `<video name> - poses.json`:

```json
{
  "app": "pose-loop",
  "video": "Morning yoga class.mp4",
  "poses": [
    { "name": "Cobra", "start": 45, "end": 70.5 },
    { "name": "Downward dog", "start": 70.5, "end": 102 }
  ]
}
```

Loading it **replaces** the poses you have for the open video. Flows in the file are added, and replace flows with the same name. **Undo** is offered for a few seconds.

### Suggestions

This is a list to check first, such as one made by Claude. The difference is `"review": true`:

```json
{
  "app": "pose-loop",
  "review": true,
  "video": "Morning yoga class.mp4",
  "poses": [
    { "name": "Cobra", "start": 45, "end": 70.5, "why": "Named at 0:47" },
    { "name": "Child's pose", "start": 102, "end": 130, "why": "Not sure of the end", "on": false }
  ]
}
```

Loading it shows a list with tick boxes. **Add … poses** adds the ticked ones to the poses you have, and skips exact duplicates. **Discard** drops the list.

### Every field

| Field | Needed | Type | Meaning |
|---|---|---|---|
| `poses` | Yes | List | The poses, in the order shown in the app |
| `review` | No | `true` / `false` | `true` means check first. Missing means a saved copy |
| `flows` | No | List | Your saved flows, each with a `name` and its own `poses` list in playing order. Used only in a saved copy |
| `app` | No | Text | Shows which app made the file. Not checked |
| `video` | No | Text | A note for you. The app does not check that it matches |

Inside each pose:

| Field | Needed | Type | Meaning |
|---|---|---|---|
| `name` | Yes | Text | Pose name |
| `start` | Yes | Number | Start, in seconds from the beginning of the video |
| `end` | Yes | Number | End, in seconds |
| `why` | No | Text | Reason for a suggestion. Used only with `review` |
| `on` | No | `true` / `false` | `false` starts unticked. Used only with `review` |

Any other field is ignored.

### Rules

- **Times are seconds, as numbers.** Write `70.5`, not `"1:10.5"`. To convert: hours × 3600 + minutes × 60 + seconds, so 1:05:30 is 3930.
- A pose without a name, or with a time that is not a number, is left out without a message.
- Times past the end of the video are moved inside it. A pose lasts at least 0.3 seconds.
- Gaps and overlaps between poses are allowed.
- Text needs double quotes `"`. Put a comma between poses, but not after the last one. One mistake makes the whole file unreadable, and the app says "That file has no saved poses in it."
- Open the matching video before loading. With another video, the poses land at the wrong moments.

## 6. AI suggestions (laptop, optional)

**Suggest with AI** listens to the teacher's words, looks at small stills, and suggests poses for you to check. You can also paste a script or a list of pose names.

It needs Python, ffmpeg and Claude Code. Sign in once in PowerShell:

```powershell
claude auth login
```

- Speech is turned into text on the laptop.
- The text, the stills and your script are sent to Claude and count towards your Claude usage. The video file is not sent.
- Transcripts are kept in the `transcripts` folder, so a second try on the same video is quicker.

**Without signing in:** in a Claude chat, type `/watch:watch`, give the path of the video, and add "make a Pose Loop suggestions file". Load the result with **Load copy**.

## 7. Phone

**With or without a copy**
- **Copy (safer):** the video is copied into the app once and then opens by itself. It needs free space of about the size of the video.
- **Play without copying:** tap this button while the copy runs. It saves space, but you choose the video again each time you open the app, and Android may stop sharing the file.

**Your videos:** once a video is kept in the app, **Open video** shows the list. **Remove** frees the space; the original file and your poses stay.

**Move poses between laptop and phone:** they do not sync. Use **Save copy** on one, send yourself the file, and **Load copy** on the other. This works even if the video has a different size there, as long as its timing is the same.

**Get a new version:** open the app with internet, wait about 10 seconds, close it and open it again.

## 8. Where things are saved

- **Poses** are saved automatically in the browser, for each video, by file name **and** size together, so two videos never share poses by accident. If you rename a video, the app sees that the size is the same as before and asks whether to use the saved poses and flows.
- **Speed and Auto pause** are remembered. Loop starts ready to repeat each time you open the app.
- **Clearing the browser's site data deletes** the poses and, on the phone, the copied videos. Another browser starts empty. Keep a **Save copy** file as a backup.

## 9. Problems

| Problem | Try this |
|---|---|
| The page does not open on the laptop | Start **Pose Loop.bat** and keep its window open |
| The video does not open | Convert it to MP4 (H.264) |
| "The video stopped" | **Try again**, then **Open video**. Your poses are safe |
| The phone stops the copy | Tap **Choose it again** and pick the same video. It goes on from where it stopped |
| Android shows a photo grid, not folders | Use the menu there to browse files. Videos from the photo grid can stop working |
| "That file has no saved poses in it" | Check the JSON rules in section 5 |
| Anything else | Press **Details**, then **Copy**. It shows what happened |

## 10. Files and updating

| File | What it is |
|---|---|
| `Pose Loop.bat` | Starts the laptop version |
| `index.html` | The whole app |
| `server.py` | Shows the app on this laptop only, and runs the AI step |
| `build_phone.py` | Makes the `phone` folder from `index.html` |
| `phone\` | The 5 files of the phone version. Do not edit them by hand |
| `transcripts\` | Appears after the first AI suggestion |

**After changing `index.html`:**
1. Refresh the page on the laptop.
2. Make the phone version again (the icons need `pip install pillow`):

   ```powershell
   python build_phone.py
   ```
3. Upload the 5 files from `phone` to the GitHub repository `pavanyogi/pose-loop`, branch `main`. The site updates in a minute or two.

The AI step uses a separate speech-to-text script. Its location is set by `TRANSCRIBER` in `server.py`.

## 11. My flows

A flow is your own short practice: only the poses you choose, in your order.

**Make one**
1. Open the video, then press **My flows** at the top.
2. Search by name or number and tick the poses. Enter adds the first pose found. Small spelling differences are fine: `halaasana` finds Halasana.
3. Put them in order: drag the dots (laptop), or use **↑** and **↓**. **Repeat** adds a pose once more, and **✕** takes it out.
4. Type a name and press **Save flow**.

**Sr no** is the place in your flow. **Pose** is the number in the full list.

**Play one:** press **Play** beside its name. The video plays only those poses, jumps from one to the next, and stops after the last. The timeline and the time show the flow, not the whole video. Next, Previous, Loop, Auto pause and speed work as usual. **All poses** goes back to the full list.

**Change one:** click its name, change it, and press **Save flow** again.

Flows belong to one video and are saved in the browser with its poses. If you rename or correct a pose, the flows use the change. If you delete a pose, flows that had it still play it, with **–** as its number.

## 12. Load from YouTube

Use this to practise with a video without downloading it.

1. Press **Load from YouTube**, paste the link, and press **Load**.
2. Mark poses, loop them and make flows as usual.

Next time, press **Load from YouTube** again: videos with saved poses are listed there, so you do not need the link.

**Already marked the same video as a file?** Open the file and press **Save copy**. Then open the link and press **Load copy**. The times fit if it is the same video, not a shorter or longer cut.

**What is different from a file**
- The internet must stay on, and YouTube may show ads. The app cannot skip them.
- A jump to another pose can take a moment, because YouTube has to load that part.
- The fastest speed is 2×.
- **Suggest with AI** is hidden, because it needs the video file.
- Some videos do not play outside YouTube. The app tells you when that happens. Live streams do not work.

Poses are saved in the browser under the video's YouTube ID, so two videos never share them. Only the video comes from YouTube; your poses and flows are not sent there.
