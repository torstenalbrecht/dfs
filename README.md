# Air Traffic Controller Test Trainer

A practice tool for the aptitude tests taken by prospective air traffic controllers in Germany. It covers the two areas of the online stage at DFS (Deutsche Flugsicherung): numerical reasoning and spatial ability.

Everything is in a single HTML file without dependencies. The interface is in German.

> This is an unofficial project and not affiliated with DFS or DLR. The tasks are modelled on the publicly known test areas. They are not the original tests, which are not public.

## Modules

| Area | Module | What you practise |
|---|---|---|
| Numbers | Mental arithmetic | Basic operations, percentages, fractions and decimals at speed |
| Numbers | Aviation word problems | Speed, distance and time in knots and nautical miles, descents, catching up, units, UTC times |
| Numbers | Number series | Differences, factors, interleaved series |
| Spatial | Courses and directions | Headings after turns, reciprocal headings, clock positions, compass directions |
| Spatial | Mental rotation | Telling rotated shapes from mirrored ones |
| Spatial | Cube nets | Which faces are opposite each other? |
| Spatial | Radar picture | Positions from the pilot's point of view, comparing arrival times |

## Two ways to practise

- **Single module:** 10 tasks, each with the solution and an explanation straight away.
- **Exam simulation:** 24 mixed tasks in 18 minutes with no feedback until the end, followed by results per area and all solutions.

The tasks are generated at random, so you can repeat them as often as you like. Keys `1` to `4` choose an answer, `Enter` moves on.

Your best scores are stored only in your browser (`localStorage`). Nothing is sent to a server.

## Usage

Open `index.html` in a browser. That's all.

To host it with Docker Compose (nginx):

```bash
docker compose up -d
```

The trainer is then at `http://127.0.0.1:3014`. The port is only open locally, so put a reverse proxy or tunnel in front of it to make it public.

## Files

```
index.html    the whole app: tasks, interface and styles
compose.yml   nginx container that serves index.html
```

Information about the selection process in the app may change. The official source is [karriere.dfs.de](https://karriere.dfs.de).
