1. Not sure if you need to go to folder where site is
	- cd Vaults
2. run npx quartz build --serve to run locally and preview changes
	- ctrl + c to stop it
3. Use a premade theme by opening quartz.config.yaml
	- look for
```
  - source: "@quartz-themes/core"
    enabled: true
    options:
      theme: Material Gruvbox
      mode: both
```
- find themes at https://github.com/saberzero1/obsidian-theme-archive/blob/master/gallery/README.md
- you can also enable style settings
```
- source: "@quartz-themes/core"
	enabled: true
    options:
      theme: Material Gruvbox
      mode: both
      styleSettings: [path to data.json in Style Settings plugin]
```
4. I don't really understand hosting
	- Follow the steps to setup a gihub page
	- I had trouble with just copying and pasting from documentation, I think because there has been different versions of quartz so
5. To test out changes 
	- open terminal
	- go to folder where quartz lives: `cd Vaults/quartz`
	- `npx quartz build --serve`
	- now you can visit http://localhost:8080
6. To publish changes to website, we update our github repository with the following lines in terminal with`npx quartz sync` and `git push -u origin v5`