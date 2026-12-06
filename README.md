# Hooked on TikTok: Study 2 Experiment Code

> **Note:** This is an anonymized version of the repository prepared for peer review. Author names and affiliations have been removed and will be added after the review process.

This repository contains the code for **Study 2** of the paper *"Hooked on TikTok: The Role of Microflow in Advertising Evaluations"*. Study 2 is a 2 × 2 between-subjects online experiment run in a simulated TikTok-like short-form video feed. It tests whether two perceived affordances of TikTok's For You Page, **recommendation accuracy** and **navigational effortlessness**, causally affect microflow (fluency and absorption) and, through microflow, evaluations of a video ad embedded in the feed.

The feed is an adapted version of [DICE TikTok](https://github.com/Howquez/DICE-tiktok), part of the DICE (Digital In-Context Experiments) platform (Roggenkamp et al., 2026), and is built with [oTree](https://otree.readthedocs.io/en/latest/).

## Experimental design

Participants are assigned to one of four conditions:

| Factor | High | Low |
|---|---|---|
| **Recommendation accuracy** | All five feed videos come from the participant's **most preferred** topic | All five feed videos come from the participant's **least preferred** topic |
| **Navigational effortlessness** | Participants **swipe** to the next video, as on TikTok | After each video, a black screen with a **Continue** button appears, and it must be clicked before the next video plays |

- **Topics.** Participants rank three predefined topics (sports, food, travel) from most to least preferred. The middle-ranked topic is never shown, so the two accuracy conditions contrast the most and least preferred topics.
- **Assignment.** Conditions are balanced so that every four consecutive participants cover all four conditions exactly once.
- **Low-effortlessness condition.** No waiting time is enforced on the Continue screen; the button can be clicked as soon as it appears. Time spent on this screen is recorded (see *Data recorded*).

## Procedure

1. **Consent**
2. **Topic ranking:** participants rank sports, food, and travel from most to least preferred.
3. **Briefing:** participants are asked to browse the feed as they normally would on TikTok.
4. **Feed:** five topic videos followed by the focal ad (position 6). Videos play automatically with sound on. Participants can skip ahead or scroll back, but must swipe through all videos to continue.
5. **Redirect to the questionnaire (Qualtrics):** an anonymous participant ID is passed in the URL so that questionnaire responses can be matched to the app's behavioral log.

The questionnaire measures (perceived recommendation accuracy, perceived effortlessness, microflow fluency and absorption, attitude toward the ad, and advertising value) are collected in Qualtrics and are described in the paper. They are not part of this repository.

## Stimuli

- **16 videos in total:** 5 videos for each of the three topics, plus one advertising video.
- **Focal ad:** an 8-second video ad for a desk lamp from a fictitious furniture brand. It is identical across all topics and always appears at position 6.
- **Source:** the topic videos were selected from Canva's free stock TikTok video library and edited by one person to keep editing quality constant. All videos were pretested before the main study.
- **Matched by position:** displayed engagement metrics (likes, comments, reshares) are identical across topics at each feed position, and video lengths are closely matched (within about 2 seconds). For example, the video at position 3 always shows 891 likes, 95 comments, and 140 reshares, whatever the topic. This holds social-proof cues and video length constant across conditions.
- **License of the videos:** the video stimuli come from Canva's stock library and are not covered by this repository's license.

Screen recordings of all three topic feeds in both navigation conditions are available on OSF: [OSF link].

All feed content is defined in `DICE/static/data/friction_scroll_videos.csv` (semicolon-separated, 18 rows: one per topic × position, with the ad row repeated for each topic). Its key columns are:

| Column | Description |
|---|---|
| `condition` | Topic: SPORT, FOOD, or TRAVEL |
| `sequence` | Position in the feed (1–6) |
| `video` | Video file (in `DICE/static/mp4/`) |
| `text`, `username`, `handle` | Caption and poster identity shown with the video |
| `likes`, `reposts`, `replies` | Displayed engagement metrics, identical across topics at each position |
| `is_ad` | `1` for the focal ad |

## How the paper's terms map to the code

| Paper | Code |
|---|---|
| Recommendation accuracy: high / low | `preference_alignment`: most / least preferred topic |
| Navigational effortlessness: high / low | `nav_condition`: `normal` / `friction` |
| Sports / food / travel | `condition`: SPORT / FOOD / TRAVEL |
| Focal ad | CSV row with `is_ad = 1` (position 6) |

## Running the experiment locally

Requirements: Python 3 and pip.

```bash
# from the root folder of this repository
pip install -r requirements.txt
otree devserver
```

Then open <http://localhost:8000/demo/FrictionScrollStudy>. This creates a demo session with four participants, one per condition, and gives you a play link for each.

To check the stimulus file (row count, all positions present for each topic, ad placement, and matched engagement metrics across topics), run:

```bash
python -m pytest tests/test_csv_validation.py -v
```

## Data recorded

The app's behavioral log contains one row per participant × video:

| Field | Description |
|---|---|
| `condition` | Video topic: SPORT, FOOD, or TRAVEL |
| `nav_condition` | Navigational effortlessness condition: `normal` (high) or `friction` (low) |
| `preference_alignment` | Recommendation accuracy condition: most (high) or least (low) preferred topic |
| `topic_ranking` | The participant's final topic ranking, most to least preferred (e.g. "FOOD, SPORT, TRAVEL") |
| `topic_ranking_initial` | The order initially displayed on the ranking page. Identical to `topic_ranking` means the participant did not reorder; different means they did; blank means the ranking script did not run, so treat `topic_ranking` with caution for that row |
| `sequence_position` | Position of the video in the feed (1–6) |
| `watch_time_seconds` | Seconds the video was actually playing |
| `video_length_seconds` | Length of the clip |
| `watch_percentage` | Watch time as a percentage of clip length |
| `liked` | Whether the participant liked the video |
| `has_comment` / `comment` | Whether the participant commented, and the comment text |
| `friction_delay_seconds` | Time spent on the Continue screen before this video (low-effortlessness condition only) |
| `voluntary_hesitation_seconds` | Same as `friction_delay_seconds`; because no wait is enforced, all of this time is voluntary |
| `ad_clicked` | Whether the participant clicked the ad's "Learn more" button |
| `completed_feed` | Whether the participant reached the end of the feed |
| `last_position_viewed` | The last feed position reached |
| `total_watch_time_seconds`, `session_duration_seconds`, `completion_rate` | Session-level totals, repeated on every row for that participant |

Device information (device type, screen resolution, touch capability) is also recorded per participant.

Participants who leave before reaching the feed (for example, during topic ranking) do not appear in the log, so the number of logged participants may be lower than the number of recruitment-platform submissions.

## Platform

Designed for mobile browsers (iOS Safari, Android Chrome) as the primary target. Also tested on Chrome on macOS and Windows.

## Credits, License & Citation

This project is an adapted version of **DICE TikTok** by Hauke Roggenkamp (<https://github.com/Howquez/DICE-tiktok>), part of DICE (Digital In-Context Experiments).

### Changes made

Adapted by: *[Anonymized for review]*

- Added a topic ranking page and assignment of the feed topic based on the ranking (recommendation accuracy manipulation)
- Added the low-effortlessness navigation condition (Continue screen between videos)
- Added balanced assignment to the four experimental conditions
- Created the stimulus set: three topics with five videos each, plus one focal ad, with video length and engagement metrics matched across topics
- Added behavioral measures such as watch percentage, time on the Continue screen, ad clicks, and feed completion
- Added automated validation tests for the stimulus file

### License

Like the original, this project is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): non-commercial use only, and adaptations must be shared under the same license. See the `LICENSE` file.

### Citation

If you use this project in a published study, please cite the original DICE paper (see also the "Cite this repository" button on GitHub):

> Roggenkamp, H., Boegershausen, J., & Hildebrand, C. (2026). DICE: Advancing Social Media Research Through Digital In-Context Experiments. *Journal of Marketing*. https://doi.org/10.1177/00222429251371702
