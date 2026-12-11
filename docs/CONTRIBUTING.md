# Contributing

For anyone changing this repository's files. To install and use `cffs`, the [README](../README.md) is all you need.

## What you need

[Node.js](https://nodejs.org/) 18 or later. `npm install` sets up the rest.

## Building and running it from source

```bash
npm install
npm run build
```

The compiled output is written to the `dist/` directory, which is not committed; run it with `node dist/cli.js` or
`npx cffs`. To run directly from TypeScript without compiling:

```bash
npm run dev -- <command> [options]
```

The source is in `src/`: `cli.ts` is the command line, and `lib/` holds the image, directory and file-name code.

## Checks

- **`npm run build`**: the TypeScript compiles.
- The repository has no automated tests. Try a change on an image with `npm run dev`: create one, add, list, extract
  and remove files, and compare what comes out with what went in.

## Conventions

- **The format is the BIOS's.** `cffs` writes the format the AC6502 BIOS reads and writes, in BIOS 1.x and 2.x, and
  [FORMAT.md](FORMAT.md) describes it byte by byte. A change here must still be one the BIOS reads, and FORMAT.md
  changes with it.
- US English, and the names: AC6502 (the family), A.C. Wright (the author), A.C. Wright Design (the copyright holder).

## Sending a change

Open a pull request, one change to a pull request. Say what changed and how you checked it.
