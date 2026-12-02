# Epic YT Idea Research

Use this skill when the user wants to find a proven YouTube video idea in a niche before making a video. The skill checks real demand with vidIQ, measures the competition on the exact title, studies the title format behind the winning videos, and ends with a clear traffic light verdict.

## Connect vidIQ and check credits

- Read the vidIQ connector doc at `/opt/hatch/connectors/vidiq_mcp/CONNECTOR.md` and confirm the connection is live before doing any research.

- Check the credit balance first with `vidiq_balance` and tell the user if credits are too low to finish the research.

- Spend credits carefully. Prefer search, outlier and keyword tools, and avoid `vidiq_video_watch` for this workflow unless the user agrees, because it costs far more per call than the other tools.

## Ask the user and set the four gates

- Ask the user for their niche first. One short word or phrase is enough, such as history, football, personal finance or kids songs.

- Ask the user to pick the minimum views a proven video must have. Offer 100,000, 200,000, 500,000 or 1,000,000 views, with 1,000,000 as the default if they skip the question.

- Ask the user to pick the minimum views per hour, called VPH. Offer 100, 200, 300, 500 or 1,000, with 300 as the default.

- Ask the user to pick the minimum monthly search volume for the topic keyword. Offer 10,000, 20,000 or 50,000 searches per month, with 20,000 as the default.

- Ask the user to pick the competition limit, meaning the most videos that may already use the exact same title. Offer 20, 10, 5 or 2 videos, with 10 as the default.

- Ask all four questions in one short message with the choices listed, and let the user answer by tapping an option or typing the numbers. Do not start researching until the niche and the four gates are set.

## Find proven videos in the niche

- Search the niche with `vidiq_outliers`, `vidiq_youtube_search` and `vidiq_trending_videos`, using the niche words and the topic words viewers actually search for.

- Pull the real numbers for each candidate with `vidiq_get_videos_by_ids` or `vidiq_video_stats`, and keep only the videos that pass both the views gate and the VPH gate.

- Aim to collect at least 7 passing videos. Widen the search words if fewer pass, and say honestly how many passed if 7 cannot be found.

## Check search demand

- Run `vidiq_keyword_research` on the main keyword behind each passing idea.

- Keep the ideas whose keyword passes the search volume gate, and record the monthly volume for every idea you report.

- Drop an idea whose keyword falls far below the gate, or mark it down in the verdict if it only just misses.

## Check exact title competition

- Search each winning title word for word with `vidiq_youtube_search`.

- Count how many videos already use that exact title or a near identical copy of it.

- Compare the count with the competition limit the user picked, and record the count for every idea you report.

## Study the title format and suggest new titles

- Break each winning title down into its format, meaning the repeatable pattern with the topic swapped out, such as a warning, a countdown, a forbidden topic or a before and after promise.

- Search the same format in at least two other niches and check whether videos using that format also earn strong views and VPH there. A format that wins in several niches is far safer to copy than one that won only once.

- Build alternative title ideas for the user by keeping the proven format and fitting it to their niche and channel, using `vidiq_generate_titles` for drafts and `vidiq_score_title` to check them.

- Check the competition count for the best alternative titles too, so a suggested title is not already crowded.

## Give the traffic light verdict

- Give every idea one verdict. Green light means it passes all four gates and its title format is already proven in at least one other niche, so it is worth making.

- Yellow light means it passes the views and VPH gates but narrowly misses one other gate, or its format is not yet proven outside this niche, so it can work with a stronger title or thumbnail.

- Red light means it fails the views or VPH gate, or the exact title competition is far above the limit the user picked, so it is not worth making as it stands.

- State the numbers behind every verdict, so the user can see why each light was given.

## Present the result

- Open with a short summary of the niche, the gates used and the best idea with its verdict.

- List the proven videos, at least 7 when found, each with its title, channel, views, VPH, monthly search volume, exact title competition count, its traffic light, a link to the video and its thumbnail image.

- Follow with the suggested alternative titles, each with its competition count.

- Close with other suggested video ideas that came out of the research, meaning nearby topics that passed or nearly passed the gates.

- Keep the whole output simple, short and easy to scan. Skip jargon and long explanations.

## Available connectors

- [vidIQ](/opt/hatch/connectors/vidiq_mcp/CONNECTOR.md) for YouTube search, outlier videos, keyword search volume, video stats, title scoring and title generation.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [YouTube](https://www.youtube.com/) for opening a source video or checking an exact title by hand when vidIQ data looks thin. Treat what vidIQ reports as the numbers of record and use the site only to look, not to replace them.
