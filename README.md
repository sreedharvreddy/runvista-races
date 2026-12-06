# RunVista race list

Popular 10K, half marathon and marathon races in India, offered in the RunVista iPhone app when a
runner chooses a race. The app downloads `races.json` at most once a week.

- Only races whose date is confirmed by the organiser or by agreeing listings.
- Each race names its source (`source`) and links to its page (`url`, https only).
- Changes come as pull requests and are checked by a person before they are merged.

Format (version 1):

```json
{"version": 1, "checked": "YYYY-MM-DD", "races": [
  {"name": "…", "city": "…", "date": "YYYY-MM-DD", "distances": ["full", "half", "10k"],
   "source": "iFINISH", "url": "https://…"}
]}
```
