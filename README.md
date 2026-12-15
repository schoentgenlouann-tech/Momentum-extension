# Stillpoint

## Purpose

Stillpoint replaces Chrome's New Tab page with a quiet, local-first space for checking the time, choosing a daily priority, managing a short task list, and finding inspiration. It also offers a curated photo library and optional local weather.

## Screenshot

![Screenshot of the Stillpoint new-tab dashboard](docs/stillpoint-preview.png)

This screenshot shows the running interface, including its clock, weather controls, daily intention, task list, and quote area.

## Data collection

- The clock and date use the device's local time; they are not sent elsewhere.
- Tasks, intentions, custom quotes, and selected or uploaded backgrounds are provided by the user and stay in local browser storage.
- Weather is the only network feature. After the user enables it, the extension sends location coordinates to Open-Meteo to request a forecast. When using city search, the city name is sent to Open-Meteo's search endpoint, then returned coordinates are used for the forecast.
- Location coordinates and forecast results are not saved. The forecast may refresh in new tabs after location permission has been granted.
- The extension does not include account, analytics, or advertising features.

## Data persistence

- In the installed extension, tasks, the selected background, the current day's intention, custom quotes, and quote visibility preference use Chrome extension local storage.
- When previewed outside the extension, the page uses browser local storage as a fallback.
- Custom backgrounds are resized and compressed before being stored. The bundled photo library and built-in quotes work offline.
- Weather data is held only for the current page session; weather requests require a network connection.

## User interaction

- Add, complete, reopen, delete, and reorder tasks with the list controls.
- Set, edit, or clear one intention for the local calendar day.
- Use **Personalize quotes** to hide or show the daily quote and add or remove custom quotes. Authors are optional.
- Choose a bundled scene, upload an image, or drop a JPG, PNG, WebP, or GIF onto the page. Reset to restore the default scene.
- Select **Add local weather** and allow location access, or use city search where available. Weather is provided by Open-Meteo.

## Setup

Stillpoint is a Chrome Manifest V3 extension. It has no package installation or build step.

1. Open `chrome://extensions`.
2. Turn on **Developer mode**.
3. Select **Load unpacked** and choose this project folder.
4. Open a new tab to see Stillpoint.

After editing the extension files, select **Reload** on the Stillpoint tile in `chrome://extensions`.

See [PM-doc.md](PM-doc.md) for product decisions, scope, and acceptance criteria.

## Learning

- I learned what a Chrome extension actually is: a small piece of software that uses familiar web technologies, but is loaded and managed by the browser. This project uses HTML for the page structure, CSS for the visual design, and JavaScript for the behavior.
- I learned how to install an unpacked extension by opening `chrome://extensions`, turning on Developer mode, selecting Load unpacked, and choosing this project folder. I also learned how to activate or deactivate it with the switch on its extension tile, open it as the New Tab page, and reload it after making changes.
- I learned that I could use Chrome's puzzle-piece Extensions menu to open and manage extensions, and that turning an extension off does not delete it or its files. It simply stops that extension from running until I turn it on again.
- I learned that building a feature is not only about making something look correct. It is also about deciding how it should behave, what should happen when it fails, and what the user should see afterward.
- I learned to keep the user's information in browser storage instead of sending it to a server. Tasks, intentions, quotes, and the chosen background are therefore kept on the user's own browser.
- I learned that a browser extension can have two different storage contexts. When the page is previewed normally, it uses `localStorage`; in the installed extension, it uses Chrome extension storage. I created shared storage functions so the rest of the code could work in the same way in both places.
- I learned that the calendar date should come from the user's local time, not simply from a UTC date. This matters for the daily intention, because it should reset according to the user's own calendar day.
- I learned how to inspect and test a page in the browser, including checking the console, trying interactions, and repeating a flow after a change. Some problems only became visible once I used the page as a real user.
- During testing, I found that rebuilding the task list after a reorder could remove the keyboard user's active button. I fixed this by passing the moved task and its intended action back into `renderTasks`, then restoring focus to the matching control and moving it to a nearby control when the original option reached the end of the list.
- I learned that changes to an image or a task can affect browser storage limits. Resizing and compressing uploaded images helped keep my own background choices from taking up unnecessary storage.
- I learned about basic accessibility while working on this project. Clear labels, visible focus, keyboard controls, status announcements, and reduced-motion support make the project more usable for people who do not interact with it in the same way that I do.
- I learned that AI tools can help explain unfamiliar code and suggest possible fixes, but I still need to read the result, test it, and decide whether it is appropriate for the project. GitHub Copilot was helpful in VS Code, especially while reviewing issues and changing code.

## Limitations and assistance

- Weather depends on network access and the Open-Meteo service. Forecasts are limited to the data requested by the extension.
- The extension targets Chrome Manifest V3; other browsers have not been verified.
- There is no automated regression suite. Browser checks were manual, and the extension storage API was not directly verified in an installed extension context.
- Screen-reader behavior and contrast across every possible uploaded background have not been fully tested.
- The bundled background image assets do not currently have source attribution documented in this repository.
- GitHub Copilot in VS Code assisted with implementation and browser checks. No external runtime code libraries or tutorial snippets are included.

## Audit

Maintain a sanitized [AUDIT.md](AUDIT.md) in this repository recording what was checked, issues found, fixes made, and remaining limitations. Do not include secrets or sensitive details.