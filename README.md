# Clip Stitch

Join short video clips into one video, draw on top, and add titles — all in your browser.

**Use it:** https://yalpe.github.io/clip-stitch/

- Add clips, reorder them, and trim each one. Split a long clip at the playhead into parts you can trim, reorder or remove separately. Undo joins the parts back together. Hide a clip to leave it out of playback and the export while keeping it, with its trims, title and drawings, in the list. Clear all empties the list in one step.
- Record your screen with microphone narration and computer sound; the recording lands in the clip list (Chrome or Edge on a computer).
- Draw with a pen or straight lines (solid, dashed or dotted), or drag a spotlight to dim everything around an area. Pen strokes and lines can end in arrowheads at one or both ends. Remove any single drawing with the eraser (Undo brings it back). Draw while paused to place a drawing at that moment, or while playing to record the strokes as you make them.
- Pick the Select tool to edit any drawing afterwards: drag it to move, drag its handles to reshape a spotlight or line, or change its color, size and style from the toolbar. Delete removes the selected drawing. In any tool, hold Alt (Option on a Mac) and drag a drawing to move it without switching tools. Everything is undoable.
- Retime a drawing on the timeline: each drawing shows a pin where it starts; click a pin to select that drawing, then drag its blue bar left or right to change when it appears without changing how long it shows (it can move across clips, and snaps to clip starts). Where several drawings start on the same spot, a numbered badge appears — click it to pick one from the list. Freeze-bound drawings slide within their frozen frame.
- Add text boxes: click to type, drag to move, click again to edit its text, size or color.
- Freeze the frame while you draw (on by default, 2 seconds): the video holds still with your drawings for as long as you set, then carries on.
- Give any clip a title: a full-screen card before it, or a caption over its first seconds.
- Mute playback while you edit; exports still keep their sound.
- Export a single MP4 (or WebM) with sound.

Nothing is uploaded: your videos are processed entirely in the browser. Works best in Chrome or Edge. Export records in real time, so keep the tab in front until it finishes.

It's one `index.html` plus its fonts in `fonts/`, with no build step and no backend. The page makes no network requests beyond its own files, and its Content Security Policy enforces that.

The fonts (Bricolage Grotesque, Figtree, JetBrains Mono) are under the SIL Open Font License; see `fonts/OFL-*.txt`.
