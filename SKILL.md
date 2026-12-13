# BlockTruth and Paloetive News Shorts

## Source the news live and find real subject footage first

- Check X first for real time crypto and business news before you build, and sweep widely across accounts and tags instead of checking only the same few sources.

- Check the live price of every asset named in the story at the slot time from CoinGecko and CoinMarketCap, and recheck it right before you upload when the build took time.

- Identify the named subject of the story before you pick any footage, and name the subject as a company, project, person, place, product or event, not as a theme such as crypto or markets.

- Search for real moving footage of that named subject first, and prefer official footage, the subject in its own setting, a founder or team member on camera, or footage of the named product, factory, store or event.

- Treat generic coin clips, trading screens, stock robots, skylines and other themed stock as filler only, and never let filler stand in for the subject.

- Record the search you ran for real subject footage, and treat a claim that no real footage exists as valid only after that documented search.

- Change the topic when real subject footage is scarce after a genuine search, instead of building the Short from generic footage.

## Build the storyboard around the subject

- Start every news Short from a storyboard table saved as storyboard.md in the video folder with time, narration, footage, keywords, link and licence for each sentence.

- Give the named subject at least half of the runtime, put the subject in the opening scene, and use other footage only in sentences that name that other thing.

- Write one sentence of narration per clip, match each clip literally to the sentence spoken at that second, and show a named action as real moving footage of that action happening.

- Use a still photo only when real moving footage truly does not exist after a genuine search, when the photo shows the exact subject, kept brief, and with the reason and search keywords recorded in storyboard.md.

- Dub every video with Considerate Bell, voice id avocado_v2:vg_id_f32, through /opt/hatch/bin/tts with --language id, at one uniform speed near 150 words per minute, and use no atempo or time stretch anywhere in the chain.

- Write the narration in everyday conversational Indonesian that is warm and friendly like people talking, keep the facts accurate, and keep the backsound at about 12 dB below the narration.

- End the video exactly when the narration ends, with no end card or logo only frame.

## Check subject presence on the final file before upload

- Check at least 10 frames spread across the final file before you upload, and count the share of runtime where the named subject is visibly present.

- Hold the upload and report to the user when the subject is below half of the runtime, when the subject is missing from the opening scene, or when a frame shows a competing brand, product or logo that the story does not name.

- Transcribe the final upload file yourself with Whisper before you upload or schedule it, check that the last sentence of the script is spoken whole, and write PARENT_VERIFY.md in the package folder with your own transcript, the last sentence and a PASS verdict.

- Run the tempo and voice coverage gates on the final file before you upload, and put both gate results in the run report.

- Check Studio Content and the slot log before you upload, never upload a duplicate title, and never upload a video the user deleted or stopped.

- Verify the finished published artifact against its production checklist before you report it done, and confirm the voice is Considerate Bell.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [X](https://x.com/) for real time news that reaches X before news sites. Carry the story topic and the accounts to check into `browser.browse` and verify the news and its timing there.

- [CoinGecko](https://www.coingecko.com/) for the live price of a named asset. Carry the asset name into `browser.browse` and verify the current price there.

- [CoinMarketCap](https://coinmarketcap.com/) for a second live price check on a named asset. Carry the asset name into `browser.browse` and verify the current price there.

- [YouTube](https://www.youtube.com/) for official footage of the named subject. Carry the subject name and the scene needed into `browser.browse` and verify that the footage shows the subject itself.

## Alternatives for better results

- Search the internet for official footage when the first video source is blocked by a sign in wall, instead of holding the slot on one failed download.

- Pick a different angle on the same story when the subject footage covers only part of the script, and rewrite the narration to follow the footage that exists.
