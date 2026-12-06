# Third-party notices

nanomon's own source code is licensed under the MIT License in
[`LICENSE`](LICENSE). The material below keeps its own copyright and license.

## nanoui

nanomon is built on [nanoui](https://github.com/justrach/nanoui), Copyright (c)
2026 Rach Pradhan, under the MIT License. nanoui carries its own notices for
mygo (MIT) and GPUI (Apache 2.0) in its
[`THIRD_PARTY_NOTICES.md`](https://github.com/justrach/nanoui/blob/main/THIRD_PARTY_NOTICES.md).

## CodeGraff (external license)

nanomon uses these from [CodeGraff](https://github.com/justrach/codegraff) and
the CodeGraff app ([source](https://github.com/justrach/harness)):

- **The CodeGraff Dark and Light palettes** (`src/theme.zig`), after
  the CodeGraff app.
- **graff in the bubble**: nanomon runs the `graff` you have installed as its
  own program (`graff -p --no-local-tools`). It does not bundle or modify
  graff.

These parts are derived from CodeGraff and come under the license CodeGraff
ships with: CodeGraff's **modified GNU AGPLv3**, Copyright (C) 2026 Rach
Pradhan and Yu Xi Lim. That license, not MIT, stays their license. It is kept
here as the original, verbatim, in
[`third_party/licenses/CodeGraff-LICENSE.txt`](third_party/licenses/CodeGraff-LICENSE.txt)
(from CodeGraff
[`389b261`](https://github.com/justrach/codegraff/blob/389b26182fef0b8070d9a976505286d693876b6c/LICENSE)).
The CodeGraff app is distributed under the same modified AGPLv3 terms.

The graff features work only with graff, which you install separately under
that license. Without graff installed, the bubble says graff isn't installed; the rest of nanomon works as usual.

nanomon's MIT license covers nanomon's own code. It does not extend to CodeGraff,
the CodeGraff app or graff.

## nanofont (SIL Open Font License 1.1)

nanomon embeds [nanofont](https://github.com/justrach/nanofont)
0.0.3 (tag `v0.0.3`, commit
`b7f284a7595c94dc00ce82c5954e987827139d32`): the four upright weights of
the UI and mono faces, in `src/fonts/`. The files keep their family names
(`Nanosans`, `Nanosans Mono`) so font registration still matches. Copyright 2026 The Nanosans Project Authors.
nanofont is derived from [Geist](https://github.com/vercel/geist-font),
Copyright 2024 The Geist Project Authors. The mono face is a modified version
of [Google Sans Code](https://github.com/googlefonts/googlesans-code),
Copyright 2025 The Google Sans Code Project Authors; "Google Sans Code" is a
trademark of Google LLC, and nanofont is not affiliated with or endorsed
by Google. All are licensed under the SIL Open Font License 1.1, kept verbatim
in [`third_party/licenses/Nanosans-OFL.txt`](third_party/licenses/Nanosans-OFL.txt).
