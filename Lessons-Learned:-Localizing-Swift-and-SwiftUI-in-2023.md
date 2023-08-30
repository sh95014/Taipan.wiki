# NOTE

### At WWDC23, Apple introduced [String Catalogs](https://developer.apple.com/documentation/xcode/localizing-and-varying-text-with-a-string-catalog), which is a much more streamlined way of solving the problem than described in this article. If your project can use Xcode 15 it's probably the way to go.

***

# Introduction

There are a lot of pages written over the years on localization, but some of the techniques are dated and now more confusing than helpful. This is an attempt to describe a simple workflow to localizing a Swift/SwiftUI app in 2023.

## Why should I care?

Localizing isn't just about getting your app translated to a foreign language. As you will see in the example below, localization mechanisms can be used to elegantly handle plural words in English, and provide a much better user experience than a message like "Processing 23 item(s)..."

# Set-up

Let's start with Apple's template for a SwiftUI app. It'll look something like this:

<img width="1400" alt="Screenshot 2023-04-07 at 2 33 54 PM" src="https://user-images.githubusercontent.com/95387068/230685876-9d486e56-37c7-4daf-8adb-5fe55da75c95.png">

First, we want to enable localization for the languages we care about. For this example, it'll be Traditional Chinese (zh-Hant). Go to the project:

<img width="1400" alt="Screenshot 2023-04-07 at 2 36 52 PM" src="https://user-images.githubusercontent.com/95387068/230687388-a5299706-e1c6-4b8c-b55f-5cc0ec40a431.png">

and add the language using the `+` button under Info → Localizations.

# Extracting localizable strings

Xcode can now scan the entire app and pull out strings that need to be localized. Go to Product → Export Localizations... and pick a location for it to save to. A `zh-Hant.xcloc` package should appear in the folder created. (Note that this could take a minute for large projects.)

The `.xcloc` files are what you would send to translators. They can work with the [XLIFF](https://en.wikipedia.org/wiki/XLIFF) file inside the package, and add translations for each language.

If you are adopting this workflow for an existing project, and already have `Localizable.strings` or `Localizable.stringsdict` files in your project, Xcode will read those and insert those strings into the `.xcloc` files it generates as well. This is hugely important when you add strings later on and re-export for translation, unlike the old `genstrings` that just wiped out old translations.

# Translating

We're not hiring a translator for this example, so we can just open the `zh-Hant.xcloc` package ourselves. Double-click and it should open in Xcode:

<img width="966" alt="Screenshot 2023-04-07 at 2 38 45 PM" src="https://user-images.githubusercontent.com/95387068/230689460-eaf77463-1dae-4940-adfc-f32532feb347.png">

As you can see, the string "Hello, world!" from the app is waiting to be translated. Let's do that:

<img width="966" alt="Screenshot 2023-04-07 at 2 39 28 PM" src="https://user-images.githubusercontent.com/95387068/230689502-a6f7c5a9-6323-4c46-b5d5-bbb2d9f3b73e.png">

save our changes, and then go back to our project. Use Project → Import Localizations... and select `zh-Hant.xcloc`. You'll see a dialog complaining about untranslated strings:

<img width="1400" alt="Screenshot 2023-04-07 at 2 40 05 PM" src="https://user-images.githubusercontent.com/95387068/230689660-2eadf162-75ce-4d6f-993c-b30824a61469.png">

but we'll ignore that and continue with the import. You can see that a new file called `Localizable.strings` was created, and the string we just translated was copied in.

To see that in action, bring up the Product → Scheme → Edit Scheme... sheet and change the App Language to "Chinese, Traditional":

<img width="1400" alt="Screenshot 2023-04-07 at 2 41 19 PM" src="https://user-images.githubusercontent.com/95387068/230690143-07c977c8-d3a1-4031-9e38-e065990cd03b.png">

That would override the system language setting and launch the app as if your system was set to Chinese. When we run our app, you can see that it displays the translated string now:

<img width="900" alt="Screenshot 2023-04-07 at 2 43 17 PM" src="https://user-images.githubusercontent.com/95387068/230690215-95466ac1-c23b-4db6-b878-b385b2d753a3.png">

# What strings get extracted for export?

Xcode doesn't extract every string by default. You can see an example here of what gets extracted and what doesn't:

<img width="1400" alt="Screenshot 2023-04-07 at 2 48 22 PM" src="https://user-images.githubusercontent.com/95387068/230691194-106c1365-12ac-4f6f-8317-5d94e98ecb82.png">

After we export, translate, and import the changes back:

<img width="900" alt="Screenshot 2023-04-07 at 2 51 40 PM" src="https://user-images.githubusercontent.com/95387068/230691288-9f64ff6e-bae6-41d4-9e99-3da2c50d5729.png">

we can intuit some basic rules without understanding what it's actually doing:

- A simple `String` doesn't just get extracted for localization, which is a good thing. It means our debug logging messages, for example, won't end up polluting the strings we send to translators.
- Strings in `String(localized:)` get extracted, just as they are in the older `NSLocalizedString()` macro.
- Strings inside `Text()` get extracted.
- Strings marked with `verbatim:` are not extracted.

We'll dive into that a bit more later.

# String interpolation

Swift allows you to embed variables inside string constants, which often makes it a lot more readable than the `printf` format parameters inherited from C. Here's a common example, perhaps for a download progress dialog:

<img width="1400" alt="Screenshot 2023-04-07 at 4 26 40 PM" src="https://user-images.githubusercontent.com/95387068/230691823-579fe18f-5fe0-4554-bc9a-b2af976c3b8f.png">

We want it to display the singular "item" or plural "items" depending on the number of items, but while that code is already distracting in English, it's untenable if you support more than a few languages. Luckily, we can create a `.stringsdict` to take care of that for us. Use File → New → File... and select "StringsDict File" to make one, and Xcode will populate it with a sample entry:

<img width="1400" alt="Screenshot 2023-04-07 at 2 56 05 PM" src="https://user-images.githubusercontent.com/95387068/230692063-881411da-0437-4d81-95bd-61c26082083f.png">

Click on `Localize...` in the right panel to create a Traditional Chinese version of this file.

## 1. Change the localized string key

Fill in here the key that would be used to look up the localized entry. Because: `"Downloading item \(currentItem) of \(totalItems)"` has two parameters of type `Int`, the key is just "Downloading item %lld of %lld":

<img width="1400" alt="Screenshot 2023-04-07 at 2 57 34 PM" src="https://user-images.githubusercontent.com/95387068/230692260-eee5aee4-3467-4cfd-a204-5aa5d491c5d3.png">

## 2. Translate the string

The value of `NSStringLocalizedFormatKey` is how you would like the string to be displayed. Because Chinese doesn't really have plurals, we're just going to translate the message as `"%2$lld 項目之 %1$lld 下載中"` and both parameters will be displayed as numbers (`%lld`).

## 3. Reordering parameters

In Chinese and other languages, sometimes it's awkward to use the same order of parameters as in English. For instance "x of y" is more naturally written as "y 之 x" in Chinese.

We explicitly reference the index of each parameter (the `2$` and `1$`) in our translation `%2$lld 項目之 %1$lld 下載中`, so that parameter 2 is displayed first:

<img width="900" alt="Screenshot 2023-04-07 at 3 02 57 PM" src="https://user-images.githubusercontent.com/95387068/230695164-5b2cab6c-154c-424f-99eb-ae5bd42f0007.png">

## 4. Now in English

Click on the checkbox next to "English" under Localization in the right panel. That would create an English version of the `stringsdict`, and we can translate the `NSStringLocalizedFormatKey` value:

<img width="1400" alt="Screenshot 2023-04-07 at 3 04 44 PM" src="https://user-images.githubusercontent.com/95387068/230692659-e141a5b8-c0a7-485f-9077-23f3d2295ea2.png">

Note that instead of using `%lld`, we wrote `%#@total@`. This means that we want to replace that with the correct plural form of that parameter. Pick a meaningful name to avoid confusion.

## 5. Defining the plural cases

We now need to define what `total` should evaluate to. First, we rename the placeholder `VARIABLE` to `total`:

<img width="1400" alt="Screenshot 2023-04-07 at 3 04 55 PM" src="https://user-images.githubusercontent.com/95387068/230692779-08062420-5e65-4b93-ac37-7c6950fe2f92.png">

We then need to define what the type of the input parameter is, by specifying `lld` as the value of `NSStringFormatValueTypeKey`.

Finally, we specify that the "one" case should evaluate to `"%lld item"` and all others should take the form `"%lld items"` as English requires:

<img width="1400" alt="Screenshot 2023-04-07 at 3 05 58 PM" src="https://user-images.githubusercontent.com/95387068/230695275-13ec4e04-b09d-47d8-b50b-7095f6557fdd.png">

And, *voilà*:

<img width="900" alt="Screenshot 2023-04-07 at 3 06 41 PM" src="https://user-images.githubusercontent.com/95387068/230693068-b683d4f8-2226-4f69-9d0e-703002517c23.png">

The dictionary will also be included next time you export localizations.

# Extracting localizable strings from custom views

If you created custom SwiftUI views that take a `String` as parameter, it can look superficially like `Text()` but the string wouldn't be extracted during export. This is because it's actually still a `String`.

What Xcode is looking for are `LocalizedStringKey` values. So in our custom view (`PurpleView` in the example below), the parameter should be declared as such:

<img width="1400" alt="Screenshot 2023-04-07 at 4 14 08 PM" src="https://user-images.githubusercontent.com/95387068/230693830-ac6f11d7-d800-43ba-a024-aee16691f15f.png">

With that change, the string `"Purple!"` would be extracted as well when you export.

# Comments

Apple recommends always filling in the optional `comment:` for each localizable string to help your translators understand the context of the word. I left those out only to declutter the examples.

You can also provide screenshots, but I've never actually tried that yet.

# Literal strings or symbolic names?

Some developers prefer to use symbolic names like `"sidebar.search.placeholder"` as the key, instead of a literal string like `"Search or Jump To..."`. That's a nice approach at least because it:

- neatly separates the same word used in different parts of the UI with different connotations;
- provides a context of where you could go find that string when testing the app; and
- avoids pushing the translation far off the screen when the string is already long.

However, I find it also really nice to just read `"Downloading item \(currentItem) of \(totalItems)"` in the source code, instead of something like `"downloading.dialog-%lld.%lld"`.

# Conclusion

As you should now see, Xcode now provides a fairly complete lifecycle that can:

- Extract localizable strings into a format suitable for translation
- Importing translated strings
- Re-exporting new strings for translation
- Re-importing translated strings
- Dealing with interpolated strings

Hope this helps!