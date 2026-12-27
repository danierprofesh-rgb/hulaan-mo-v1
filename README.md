# Hulaan Mo! 🎭

A Pinoy charades web app for barkada game nights. One person acts, everyone else guesses, and words don't repeat until you clear the history.

## Features

- **579 built-in words** picked for Filipino players around ages 25 to 30
- **Two game modes:** Classic and Frenzy
- **No repeats:** every drawn word goes into the history and won't be drawn again
- **Custom categories:** add your own words in Settings
- **Background music:** a mellow tune between rounds and a faster one while the timer runs
- **Works on phones and computers**, with light and dark themes

## Categories

Words, People, Places (with many SOCCSKSARGEN spots), Things, Brands, History, Science, Food, Drinks, Animals and Fiction (*Friends*, *Modern Family*, *Harry Potter*, *The Hunger Games*, *The Big Bang Theory*).

## How to play

Choose who acts first, then pick a mode and the categories you want.

### Classic (blue)

One word per round.

1. Pick a timer: 30, 60, 90 seconds or 2 minutes.
2. Tap **Draw a word**. Only the actor should see the screen.
3. Tap **Start timer** and act it out. No talking.
4. Tap **Guessed** or **Skip**.

### Frenzy (red)

As many words as you can before time runs out.

1. Pick a timer: 1, 2, 3, 5, 7 or 10 minutes.
2. Tap **Start frenzy**.
3. Tap **Guessed** or **Skip** to get the next word right away.
4. When the round ends, see how many words were guessed, plus the guessed and skipped lists.

## Settings

- **Sound:** turn the music off or on. Music starts after your first tap.
- **Add your own category:** type a name, then words separated by commas or new lines. Words already in the game are skipped.

Opening Settings during a Frenzy round pauses the timer.

## Saved data

Word history, selected categories and custom categories are saved in your browser only. They don't sync between devices, and clearing your browser data removes them.

## Run it

Open `index.html` in a web browser. No installation or build step is needed. An internet connection is needed to load the custom fonts.

## Deploy on Netlify

1. Upload `index.html` to a GitHub repository.
2. In Netlify, import that repository.
3. Leave the build command empty and deploy.
4. If the site is private, make it public in the project's visibility settings.

## Edit the word list

In `index.html`, find `const BANK={`. Each category is one line, with words separated by `|`:

```js
"Barkada":"Inside Joke|Favorite Tambayan|Late na Naman",
```

## Built with

Plain HTML, CSS and JavaScript in a single file. The music is generated in the browser with the Web Audio API.
