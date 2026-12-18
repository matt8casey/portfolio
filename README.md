# Matthew Casey | Robotics Engineering

My portfolio covers ROS 2 wall following on a TurtleBot 4 Lite, an accessible playground platform modeled in SOLIDWORKS, and a weighted two-jug solver using Dijkstra’s algorithm.

## Local preview

Run `python3 -m http.server 8000 --directory public` from the repository root and open [localhost](http://localhost:8000).

## Cloudflare Pages

Import this repository into Cloudflare Pages with the following settings.

| Setting | Value |
| --- | --- |
| Production branch | main |
| Framework preset | None |
| Build command | `exit 0` |
| Build output directory | `public` |
| Root directory | Repository root |

The site uses static HTML, CSS and JavaScript with no dependencies. Edit `public/index.html` to update the projects. Keep linked project images and public PDFs in the same directory.
