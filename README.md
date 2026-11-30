# Hexagonal Thought

Hexagonal Thought is a web app for hexagonal thinking. You write ideas on
hexagon tiles, then arrange and connect them to show how the ideas relate. It's
designed for teachers and students in classrooms and workshops.

The whole app is one file, `index.html`. It has no build step, no server, and no
dependencies to install.

## Features

-   Add hexagons with text, a picture, or both, and give them colours.
-   Snap hexagons together edge to edge, and add a note to any shared edge.
-   Connect hexagons with plain lines, one-way arrows, or two-way arrows. Lines
    can bend into curves and carry notes.
-   Group related hexagons under an optional name.
-   Add sticky notes and foil stars.
-   Give the board a title, pick a background, and run a countdown timer.
-   Lock the board while you present.
-   Export the board as a PDF, or save it as a `.json` file and import it later.

## Run the app

To run the app on your own computer, download `index.html` and open it in a
current version of Chrome, Edge, Firefox, or Safari.

To publish the app on the web with GitHub Pages, do the following:

1.  In this repository, click **Settings** > **Pages**.
1.  Under **Build and deployment**, set **Source** to **Deploy from a branch**.
1.  Select the `main` branch and the `/ (root)` folder, and then click **Save**.

After a minute or two, the page shows the app's web address.

## Where boards are saved

Each board is saved in the browser of the person who uses it. Boards aren't
shared between people or devices. To keep a copy or move a board, click
**File** > **Export board file**, and then use **File** > **Import board file**
on the other device.

## Status

This app is an early prototype. Feedback is welcome.
