## Navigate to your desired directory, install Next.js:
`npx create-next-app your-app-name-here`
## Next, install next-generator as a development dependency:
`npm i next-generator -D`
## Create and configure a nextGenConfig.json:
`nextGen`
You'll be prompted to enter a next-generator command, enter
`init`
This will generate a nextGenConfig with some default settings.
## nextGenConfig.json settings
### database
- `database` can currently only be set as `mongodb`. If using mongodb you'll need to install [mongoose](https://www.npmjs.com/package/mongoose) from npm by running `npm i mongoose`. 
### pageType
- `pageType` can currently be set as `none` or `tailwindcss`. If using [Tailwind Css](https://tailwindcss.com/docs/guides/nextjs), make sure to follow the install instructions for Next.js [HERE](https://tailwindcss.com/docs/guides/nextjs).
### projectRootPath
- `projectRootPath` can be configured for any route you want to prepend your generated code, but most people should just leave this blank.

## Last step
That's it! Now before running any command, all you have to do is run `nextGen` in your terminal, and you'll be prompted for a command. Now go check out [how to use next-generator](https://github.com/Traceton/next-generator/wiki/How-to-use)!