All data lives under `notes/` in the repository, in plain-text files of two types:

- **Theme files** (`.th.txt`) hold theme definitions. Any file with this extension may contain themes.
- **Story files** (`.st.txt`) hold story and collection definitions. Any file with this extension may contain stories and collections.

The format of both is straightforward and should be apparent from the entries already there.
The layout is:

```text
notes
├── collections        collections that span several story files
├── stories
│   ├── film           e.g. film-scifi-1950s.st.txt, film-ingmar-bergman.st.txt
│   ├── literature     e.g. play-shakespeare.st.txt, writing-aesop.st.txt
│   ├── television     e.g. tv-startrek-tos.st.txt, tv-twilightzone1959.st.txt
│   └── videogame      e.g. videogame-final-fantasy.st.txt
└── themes
    ├── primary.th.txt     the main body of themes
    ├── proposed.th.txt    proposed themes
    ├── timeperiod.th.txt  time-period themes
    └── _deprecated.txt    retired themes, kept for reference
```

A story file usually groups the stories of one author, series, or list, and most begin with a collection entry for those stories.
For example, the Aesop's fables collection is defined in `writing-aesop.st.txt`, and each decade of science fiction film in its own `film-scifi-*.st.txt`.
Only collections that draw on more than one story file go in `collections/`.
Browse the [notes directory](https://github.com/theme-ontology/theming/tree/master/notes) for the current list of files.
