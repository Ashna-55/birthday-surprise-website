BIRTHDAY SURPRISE WEBSITE
=========================

1) PREVIEW
- Unzip this folder.
- Double-click index.html to open it in Chrome, Edge, or another browser.
- The website works without installing anything.

2) ADD YOUR PHOTOS
- Open index.html in VS Code or Notepad.
- Create a folder named "photos" beside index.html.
- Copy three photos into that folder, for example:
    photos/photo1.jpg
    photos/photo2.jpg
    photos/photo3.jpg
- In index.html, find the three <figure class="photo"...> blocks inside #gallery.
- For each figure, add an image tag immediately after the opening <figure> tag:
    <img src="photos/photo1.jpg" alt="Our first photo">
  Use photo2.jpg and photo3.jpg for the next two.
- Remove the matching <div class="placeholder">...</div> from each figure.
- Change the captions inside <figcaption> to your own memory captions.
- Keep the photo files and the photos folder in the project when publishing.
- The "Choose our pictures" button is only a local preview helper; selected files
  are not uploaded to a hosting service and do not automatically become public.

3) PERSONALIZE THE WORDS
- Open index.html and search for the sample birthday text:
  * "Happy Birthday, my love!"
  * "Your favourite person"
  * The three memory cards
- Replace the sample lines with your own names, nicknames, memories, and message.
- Change the browser tab title by editing the <title> text near the top.

4) PUBLISH IT AS A SHAREABLE LINK (FREE OPTIONS)

OPTION A — NETLIFY DROP
- Go to https://app.netlify.com/drop
- Sign in or create a Netlify account.
- Drag the whole project folder (the folder containing index.html and photos/)
  onto the page.
- Netlify will publish it and show you a public website URL.
- Open that URL on your phone to test it, then send the link to him.

OPTION B — GITHUB PAGES
- Create a GitHub repository and upload index.html plus the photos folder.
- In the repository, open Settings > Pages.
- Under Build and deployment, choose "Deploy from a branch".
- Select the main branch and the root folder, then Save.
- Wait for GitHub Pages to publish and copy the website URL shown there.

IMPORTANT
- Test the published link in a private/incognito browser window or on another
  device to make sure the photos and page load correctly.
- Anyone with the public link may be able to view the page and photos.
  Only upload pictures you are both comfortable sharing.
- This is a static website; it does not collect or store visitor information.
