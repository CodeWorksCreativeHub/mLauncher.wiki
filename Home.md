# Welcome to the Olauncher wiki!

## Help by translating the app to your language

Here is a quick guide for translators who want to help Olauncher CF, here are some of the possible methods:

### Open a pull request

This is the preferred way.

- Fork the repository 
![png](https://user-images.githubusercontent.com/9284733/206729033-eee48c5c-2b60-473b-81ca-d416d0e39458.png)

- Copy the `strings.xml` file located in `Olauncher/app/src/main/res/values`
![png](https://user-images.githubusercontent.com/9284733/206729724-54547963-fc9e-464b-bf93-43bce640ce6a.png)

- Create a folder `values-[your-language-code]` (like `values-es` for Spanish language) in `Olauncher/app/src/main/res/` for the translated strings.xml file.
![png](https://user-images.githubusercontent.com/9284733/206730435-d1f8b0c3-24ef-48a7-bd83-1d1322403fbe.png)

```
Tip 1: to create a file subdirectory, simply add a slash (/) after the folder name to enter the folder and be able to create the files there
```
```
Tip 2: [here is a list of country codes](https://countrycode.org/)
```
```
Tip 3: - Translate all texts between the <string> and </string> tags.
```
```
Tip 4: Remember to insert a backslash \ before any apostrophe '
```
- once your translated `strings.xml` file has been created and filled in, click on the "create new file" button

- Perform the same operation for the files: located in `Olauncher/fastlane/metadata/android/en-US`
  - full_description.txt
  - short_description.txt
![png](https://user-images.githubusercontent.com/9284733/206731660-d555c204-d220-46a5-9493-396cc2386a37.png)

- Create a folder named like `en-US` but using your country code in `Olauncher/fastlane/metadata/android/` for translated description files, like for the `strings.xml` file... it's almost done ;-)

- With these three translated files in place, you can create the pull request, Or, if you want, make a few more small additions 
![png](https://user-images.githubusercontent.com/9284733/206732434-217645a0-b77d-4fa0-b949-6f57d85b2d29.png)

And There you go! all you have to do is wait for the developer to merge your additions...

### Open an issue

If you are not familiar with pull requests, you can just open an issue and post your translation there

- Simply download the latest version of these files:
  - [strings.xml](https://github.com/HeCodes2Much/Olauncher/blob/main/app/src/main/res/values/strings.xml)
  - [full_description.txt](https://github.com/HeCodes2Much/Olauncher/blob/main/fastlane/metadata/android/en-US/full_description.txt)
  - [short_description.txt](https://github.com/HeCodes2Much/Olauncher/blob/main/fastlane/metadata/android/en-US/short_description.txt)

- Translate all texts between the `<string>` and `</string>` tags.
- Remember to insert a backslash `\` before any apostrophe `'`
- Open an [issue](https://github.com/HeCodes2Much/Olauncher/issues/new) with the title: Translation in your-language
- Share the three files in the body of the issue.

#### The verification and addition of your translation will be done by the developer as soon as possible

