# bazari.sh

The page that Bazarish links lead to: `https://bazari.sh/#<kind>?<query>`.

It reads the link from the fragment, which the browser never sends to the server,
shows what the link carries and hands it to the app as `bazarish://<kind>?<query>`.

`docs/` is static and needs no build: GitHub Pages serves it as it is.

## Is AI allowed?

Yes, and it is strongly encouraged. Two things are forbidden. Comments in code that explain
the obvious: they are the first thing to fall out of step with the code when it changes.
Naming an AI as an author or co-author of a commit: the project is no place to advertise AI
companies. Pull requests are considered only when agreed on beforehand and with a guarantee
that the result was checked by hand.

## License

CC BY 4.0, see `LICENSE`. The fonts under `docs/fonts` keep their own licenses:
Roboto Mono Apache-2.0, Onest and Noto Sans Arabic SIL OFL 1.1.
