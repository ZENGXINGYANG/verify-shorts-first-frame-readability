# Verify Shorts first frame readability

## Name Shorts as an explicit check

- Add Shorts as a named dimension in the review checklist before the review starts.

- List the expected first frame text and the opening hook beside that dimension.

- Do not treat a general review with zero hits as proof that the first frame passed. A review that never mentions Shorts has not checked the first frame at all.

## Extract and inspect the opening frames

- Extract the first frame and one frame per second through the first three seconds from the rendered file, for example with ffmpeg:

  ```sh
  ffmpeg -ss 0 -i <render>.mp4 -frames:v 1 first-frame.png
  ffmpeg -ss 1 -i <render>.mp4 -frames:v 1 one-second.png
  ffmpeg -ss 2 -i <render>.mp4 -frames:v 1 two-seconds.png
  ffmpeg -ss 3 -i <render>.mp4 -frames:v 1 three-seconds.png
  ```

- Inspect those frames at the size a Shorts viewer sees them and on a real device when one is available.

- Read every word on the first frame and check that no word is cut off at an edge or hidden by player controls.

- Check contrast and size by reading the text as a viewer would read it and not by reading the source card at full size.

## Compare the opening against the script

- Compare the first frame text with the script opening and record any word that differs or is missing.

- Check that the opening hook appears inside the first three seconds and record its exact wording and time.

- Treat a missing hook as a failure even when the rest of the video passes.

## Accept or reject on the first frame

- Accept the render only when the first frame reads cleanly on a real device and the hook is present inside the first three seconds.

- Reject the render when any first frame word is unreadable or cut off or when the hook is absent.

- Record the device used, the first frame reading, and the hook check with the acceptance decision.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the Custom Connectors and MCPs skill, or build a custom connector.

## Alternatives for better results

- Run a second first frame check on a different device when the first check is close to the limit.

- Rebuild the opening card instead of patching a render whose first frame text does not fit.
