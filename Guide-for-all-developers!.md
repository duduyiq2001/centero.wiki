# Welcome to the centero wiki!
###  for build and run cloud function backend:
    set up firebase cli and emulator if not have done so: 
[tutorial](https://firebase.google.com/docs/emulator-suite/install_and_configure) 
(dont think you need to re init the firebase project)
###How to run backend on emulator:
``` 
bash
cd functions
npm install
npm run build
firebase emulators:start --import ./data --export-on-exit ./data
```
## How the system works:
>database schema
| Header 1 | Header 2 | Header 3 |
  |----------|----------|----------|
  | Row 1 Col 1 | Row 1 Col 2 | Row 1 Col 3 |
  | Row 2 Col 1 | Row 2 Col 2 | Row 2 Col 3 |
  | Row 3 Col 1 | Row 3 Col 2 | Row 3 Col 3 |


| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |
