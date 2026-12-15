# Digital scrapbook: build plan

A single-page scrapbook. Photos fill pre-arranged frames on one side; a music
player with a calendar below it sits on the other.

## How it works for the user

### Photos
1. Click an empty frame.
2. Choose a photo from the device, give it a name, and optionally add a caption and a song.
3. Press Save. The photo uploads and appears in that frame without a page reload.

There is no separate photo library: every uploaded photo belongs to one frame.
Clicking a filled frame opens the photo with its caption, song and events.

### Scrapbook pages
- Each page is a pre-arranged collage of about 8-12 frames in mixed sizes, some tilted or overlapping.
- There are three collage designs, used in turn: page 4 uses the first design again.
- Previous and Next buttons turn the pages. When every frame is full, Next leads to a new blank page.
- On phones, the collage becomes a simple two-column grid so frames stay easy to tap.

Each design is a list of frames in `public/layouts.json`. Positions and widths are
percentages of the page, so the collage scales with the screen:

```json
{ "frame": 1, "left": 4, "top": 6, "width": 34, "shape": "landscape", "rotate": -4 }
```

The browser uses this file to draw the frames, and the server uses it to check that
a frame number exists. Settle the number of frames in each design before adding real
photos, because removing a frame later would leave its photo with nowhere to go.

### Search
- Finds photos already in the scrapbook, by name.
- Typing shows a list of matching names. Capital letters don't matter, and part of a word is enough.
- Clicking a name turns to the right page and opens that photo.

Behind the scenes:
1. After a short pause in typing, the browser sends `GET /api/photos?search=bea`.
2. The server filters the saved photos by name and returns the matching ids and names.
3. JavaScript adds those names to the results list, or shows "No photos found".
4. Clicking a name sends `GET /api/photos/:id`, which returns the photo's `page` and `frame`.
5. The browser shows that page and opens the photo.

### Music
- Paste a Spotify link and a name to save a song.
- Click a saved song to play it in the Spotify embed.

### Calendar
- Shows the current month with today highlighted, and can change month.
- Click a day to see or add events. An event can be linked to a photo.

## Technologies

| Feature | Technologies |
|---|---|
| Layout | HTML, Bootstrap grid, CSS |
| Photo upload | Bootstrap modal, AJAX (`FormData`), REST `POST`, Express with `multer` |
| Collage pages | AJAX `GET`, JSON, DOM, CSS positioning and `rotate`, CSS Grid on phones |
| Search | AJAX `GET` with a query parameter, JSON, DOM |
| Music | AJAX, REST, JSON, DOM, Spotify embed |
| Calendar | JavaScript `Date`, AJAX, REST, JSON, DOM |
| Error messages | HTTP status codes, AJAX, DOM, Bootstrap alerts |

## Data

Stored in JSON files. Image files go in `uploads/`.

| Entity | Fields |
|---|---|
| Photo | `id`, `name`, `caption`, `filename`, `page`, `frame`, `songId` (optional) |
| Event | `id`, `name`, `date`, `notes`, `photoId` (optional) |
| Song | `id`, `name`, `spotifyUrl` |

## REST API

| Entity | List/search | Details | Add |
|---|---|---|---|
| Photos | `GET /api/photos?search=beach` | `GET /api/photos/:id` | `POST /api/photos` |
| Events | `GET /api/events?search=trip` or `?month=2026-12` | `GET /api/events/:id` | `POST /api/events` |
| Songs | `GET /api/songs?search=road` | `GET /api/songs/:id` | `POST /api/songs` |

- Lists return only ids and names. Without a query, they return everything.
- Details include related entities: a photo's song and events, an event's photo, and a song's photos.
- Photo details also include `imageUrl`, `page` and `frame`, so the browser knows where to put it.
- Photo uploads are sent as `multipart/form-data`. All API responses are JSON.

| Code | Used when |
|---|---|
| `200` | A request succeeds |
| `201` | Something is added |
| `400` | Input is missing or invalid, the file is not an allowed image, or the frame is taken or doesn't exist |
| `404` | The id does not exist |

After the required routes work, add `DELETE /api/photos/:id` so a frame can be
emptied and reused. It also removes the image file and unlinks its events.

## Files

```
server.js      starts the server
app.js         Express setup
routes/        photos.js, events.js, songs.js
data/          photos.json, events.json, songs.json
uploads/       image files
public/        index.html, layouts.json, css/style.css, js/{scrapbook,search,music,calendar}.js
tests/         photos.test.js, events.test.js, songs.test.js
API.md         API documentation
```

## Build order

Write each route's tests and documentation alongside the route.

1. [ ] **Setup:** Express, a basic page, ESLint, Jest, Supertest and `.gitignore`
2. [ ] **Layout:** responsive Bootstrap page, one collage design with empty frames, and placeholder panels
3. [ ] **Calendar:** month view, then the events API
4. [ ] **Photos:** click a frame, upload, and show the photo in that frame
5. [ ] **Scrapbook pages:** the other two collage designs, Previous and Next
6. [ ] **Search:** matching names, then jump to the photo
7. [ ] **Music:** songs API and Spotify embed
8. [ ] **Links:** connect photos to songs and events, and show them in details
9. [ ] **Errors:** clear messages for bad input and when the server is unavailable
10. [ ] **Polish:** photo deletion, scrapbook styling, desktop and mobile checks
11. [ ] **Submission:** finish `API.md`, record the 2-minute video, review four submissions

## Not included

User accounts, a database and the full Spotify Web API. Reconsider these only if
the mark scheme rewards them.

## To check in the full spec

- [ ] Mark scheme
- [ ] Rules on using AI
- [ ] Testing requirements
- [ ] Whether a message sequence chart must be submitted
