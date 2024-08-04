
## Vorbereitung
Für die Entwicklung im Frontend werden mehrere Dependencies benötigt wie z.B. node. Folgende Dependencies werden benötigt.

- [Node.js](https://nodejs.org/en)
- [Yarn](https://yarnpkg.com/)
- [fnm](https://github.com/Schniz/fnm) (optional)

`fnm` ist optional aber empfehlenswert, damit mit der selben Node Version gearbeitet wird. `fnm` ist ein Node.js Version Manager. Im Frontend Repository existiert eine `.node-version`, welche `fnm` versteht. Mittels folgenden Befehl in selben Verzeichnis wie die besagte Datei, wird sichergestellt, das die korrekte Node Version verwendet wird

```bash
fnm use
```

Nachdem alle benötigten Tools installiert sind, kann das Projekt initialisiert werden. Das Repository besteht aus einem Workspace, welches unter workspaces hat. So beinhaltet z.B. `backend-client` den Client für die API zum Backend und `frontend` den Code zum Frontend. Mehr dazu hier...

Als erstes werden die Dependencies für die Anwendung mittels `yarn` installiert.

```bash
yarn install
```

## Backend Client generieren



