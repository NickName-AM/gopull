# gopull

If you keep a folder full of git repos, you probably know the routine: `cd`
into each one, `git pull`, repeat. gopull does that for you. Point it at a
directory and it finds every repo underneath and pulls them all, one by one or
in parallel.

It plays it safe. Pulls are fast-forward only, so nothing gets merged behind
your back, and it never stops to ask for a password. If a repo has diverged or
its credentials are broken, it just shows up as failed in the summary at the
end. Ctrl-C stops cleanly, too, without leaving lock files behind.

## Usage

Install it (you'll need Go and `git`):

```sh
go install github.com/NickName-AM/gopull@latest
```

Then point it at a folder:

```sh
gopull ~/Development/projects          # pull everything, one at a time
gopull -p ~/Development/projects       # pull in parallel
gopull -p -j 8 ~/Development/projects  # parallel, with 8 workers
gopull --list ~/Development/projects   # just show what it would pull
```

If you leave out the folder, it uses the current directory. A few other flags
come in handy:

- `-d N` limits how deep it searches.
- `-b main` pulls `main` from `origin`. Repos that are on a different branch
  pull their own upstream instead, or get skipped if they have none.
- `-r upstream` pulls from a different remote.
- `-f` goes with `-b` and merges the named branch no matter what each repo has
  checked out. Use it carefully.

Run `gopull --help` to see all the options.

## Contributing

Contributions are welcome. To get started:

1. Fork the repo and create a branch.
2. Make your change, and add a test if it fixes a bug or adds a feature.
3. Run `go test ./...` and `go vet ./...` and make sure they pass.
4. Open a pull request that explains what you changed and why.

If you're planning something big, open an issue first so we can talk it over.

## License

MIT. See [LICENSE](LICENSE).
