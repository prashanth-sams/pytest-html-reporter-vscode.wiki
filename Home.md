# Useful Development Flow

For normal feature development:

```bash
npm install
npm run preview
```

Before a release:

```bash
npm run preview
npm run preview -- all-passed
npm run preview -- no-config
npm run preview -- error
vsce package
```

After validating the generated VSIX:

```bash
npm i -g @vscode/vsce
vsce login prashanth-sams
vsce publish --packagePath pytest-html-reporter-vscode-0.1.1.vsix
```