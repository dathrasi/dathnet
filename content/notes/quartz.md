1. Not sure if you need to go to folder where site is
	- cd Vaults
2. run npx quartz build --serve to run locally and preview changes
	- ctrl + c to stop it
3. Find themes at https://github.com/saberzero1/obsidian-theme-archive/blob/master/gallery/README.md
	- enable it by opening quartz.config.yaml, look for "@quartz-theme/core", and set theme to your choice
```
  - source: "@quartz-themes/core"
    enabled: true
    options:
      theme: Material Gruvbox
      mode: both
```
4. you can also enable style settings
	- from the documentation, I thought you could simply input the file path and perhaps I just didn't format it properly but it would say "expecting object, not a path" (something like that)
	- it worked when I just copied the contents of the style settings json file
```
- source: "@quartz-themes/core"
	enabled: true
    options:
      theme: Origami
      mode: both
      styleSettings:
          o-theme-settings@@o-color-accent: "o-red"
          o-theme-settings@@o-theme-dark: "o-gruvbox-dt"
          o-theme-settings@@o-list-distinct: false
          o-theme-settings@@o-colorful-headings: true
```
4. I don't really understand hosting
5. To test out changes 
	- open terminal
	- go to folder where quartz lives: `cd Vaults/quartz`
	- `npx quartz build --serve`
	- now you can visit http://localhost:8080
6. To publish changes to website, we update our github repository with the following lines in terminal with`npx quartz sync` and `git push -u origin v5`