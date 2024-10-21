# CodeX Site Documentation

### Overview

The CodeX Site is a NuxtJS (v2) web site communicating CodeX news, community membership, active use cases, and more. This document explains the architecture of the site, how to make basic content changes to the site (e.g. add news, use cases, or committee members), and how to deploy changes to the live version of the site.

### Important Links

#### Github Repo: https://github.com/HL7/codex-site

This is where the codebase for the site is stored and where updates to the site are made and published to the live site

#### Live Site: https://codex.hl7.org/

This is the link to the current version of the site available for the public to see. Changes need to be made and reviewed at the Github repo above before they will appear on this link

#### Nuxt Documentation: https://nuxt.com/

The CodeX site uses the Nuxt framework. You can find more about this framework at this link.

### Special Directories

Below are descriptions for all of the nuxt-specific special directories you'll see in our project, with links to documentation for learning more.

#### `content`

Empower your Nuxt application with `@nuxt/content` module where you can write in a `content/` directory and fetch your Markdown, JSON, YAML and CSV files through a MongoDB like API, acting as a **Git-based Headless CMS**.

Content changes to the site are predominantly made by editing the files in this folder as it contains files for news items, use cases, leadership team members, committee members, and stats for the community of practice.

More information about the usage of this directory in [the documentation](https://nuxtjs.org/docs/directory-structure/content).

#### `assets`

The assets directory contains your uncompiled assets such as Stylus or Sass files, images, or fonts.

Most importantly, the `img` folder within `assets` contains all images, infographics and illustrations on the site, as well as another folder containing all headshots for the leadership team on the Community page

More information about the usage of this directory in [the documentation](https://nuxtjs.org/docs/2.x/directory-structure/assets).

#### `components`

The components directory contains your Vue.js components. Components make up the different parts of your page and can be reused and imported into your pages, layouts and even other components.

More information about the usage of this directory in [the documentation](https://nuxtjs.org/docs/2.x/directory-structure/components).

#### `layouts`

Layouts are a great help when you want to change the look and feel of your Nuxt app, whether you want to include a sidebar or have distinct layouts for mobile and desktop.

More information about the usage of this directory in [the documentation](https://nuxtjs.org/docs/2.x/directory-structure/layouts).

#### `pages`

This directory contains your application views and routes. Nuxt will read all the `*.vue` files inside this directory and setup Vue Router automatically.

More information about the usage of this directory in [the documentation](https://nuxtjs.org/docs/2.x/get-started/routing).

#### `plugins`

The plugins directory contains JavaScript plugins that you want to run before instantiating the root Vue.js Application. This is the place to add Vue plugins and to inject functions or constants. Every time you need to use `Vue.use()`, you should create a file in `plugins/` and add its path to plugins in `nuxt.config.js`.

More information about the usage of this directory in [the documentation](https://nuxtjs.org/docs/2.x/directory-structure/plugins).

#### `static`

This directory contains your static files. Each file inside this directory is mapped to `/`.

Example: `/static/robots.txt` is mapped as `/robots.txt`.

More information about the usage of this directory in [the documentation](https://nuxtjs.org/docs/2.x/directory-structure/static).

### How to Build and Run Locally

The instructions below allow you to start a local instance of the site in order to test that your changes work as expected before deploying to the live site

```
# install dependencies
$ npm install

# serve with hot reload
# open 'localhost:3000' in the browser of your choice to see the site
# running the site this was means changes made while the site is running will automatically take effect
$ npm run dev

# build for production and launch server
# open 'localhost:3000' in the browser of your choice to see the site
# running the site this was means that the site will need to be rebuilt and started again in order to see changes made after launching
$ npm run build
$ npm run start

# generate static project
$ npm run generate
# Note: ^ this is run and deployed to our GH-pages branch automatically with a Git-hook
```

For detailed explanation on how things work, check out the NuxtJs [documentation](https://nuxtjs.org/).

### Github Repo Information

For more information about using git see the [documentation here](https://git-scm.com/docs)

#### Git branches

- `main`: This is the primary version of the codebase, changes to the site should be branched off from here and merged back into here
- `gh-pages`: A helper branch used to deploy the site via Github Pages. You should never have to interact with this branch directly
- All other branches should be individual feature branches that are merged into main and deleted afterwards

#### How to Deploy Changes to the Site

1. After making necessary changes to the site and testing them locally, commit and push changes to the Github repository
2. Create a pull request and review changes
3. After reviewing changes, merge the pull request
4. After merging, Github actions should automatically deploy the new version of the site here: https://codex.hl7.org/

### Site Content Change Walkthroughs

#### How to Add a News Item

1. Navigate to `codex-site/content/newsItems.csv`. You should see a CSV with rows that match up to the current news items
![news1](https://github.com/user-attachments/assets/21bae19c-797e-4ee3-a735-b1ee3155cb31)
![news2](https://github.com/user-attachments/assets/79d5893d-1d07-42c1-bb7c-94ac4334b055)

2. The site can only support 3 news items, so be sure to remove the oldest news item before adding a new one

3. News items should have 5 columns and each should be wrapped in quotation marks (`""`)

   1. `title`: The title of the news story that appears at the top of the news item
   2. `summary`: The main body of test of the news item appearing in the center of the news item
   3. `source`: The name of the news source, appearing between the title and summary in the news item
   4. `date`: The date of the news item, appearing between the title and summary in the news item
   5. `link`: A link to the news article that will open in a new tab when the user clicks on the title of the news item. Note: a news item may only have one link

4. Add a new news item according to the above specifications and run the site locally ([see instructions above](#how-to-build-and-run-locally)) and you should see your new news item in the News section of the site 
![news3](https://github.com/user-attachments/assets/a100c8eb-1bc9-41fb-be3c-613f12168fa1)
![news4](https://github.com/user-attachments/assets/c76a9991-3b4e-4224-927e-2ce456909a18)

#### How to Add or Update a Use Case

1. Navigate to `codex-site/content/uses`. There should be 3 JSON files: `planning.json`, `discovery.json`, and `execution.json` that correspond to the 3 possible statuses of use cases

2. Open the JSON file that corresponds to the status of your new use case (in this example, we will add a use case to the "In Planning" section, so we open `planning.json`). You should see a list of use cases that matches what is currently on the site.

![usecase1](https://github.com/user-attachments/assets/a62f8601-5682-42fc-a0e0-3aea10e28dd3)
![usecase2](https://github.com/user-attachments/assets/39178c7a-3f6f-4b72-bfae-dc285a3ff8c4)

3. To add a new use case add a new JSON object  containing 4 fields described below to the list:

   1. `title`: Title of the new use case. Should be a text string contained in quotation marks (`""`)
   2. `description`: Description of the new use case. Should be a text string contained in quotation marks (`""`)
   3. `url`: A URL that will open in a new tab when the user clicks on the title of the use case. Should be a valid URL contained in quotation marks (`""`)
   4. `newDomain`: Dictates whether the use case has the "NEW DOMAIN" tag next to it in the list of use cases. Should be either `true` or `false`

4. After adding a new use case as described above and generating the site, you should see your new use case and the number of use cases in the stage should be updated appropriately. Note: use cases appear in the order they are in in the JSON file, so place your new use case accordingly if you want it in a specific order in the list.

![usecase3](https://github.com/user-attachments/assets/4816bc3e-eb66-4c0c-8b64-c9340b3a1aa3)
![usecase4](https://github.com/user-attachments/assets/13dcee71-bac8-4294-b0b7-ef4eb86b4258)

5. To update the status of a use case, simply remove the use case from it's current JSON file and place it in the appropriate one. For example, we could move our New Use Case from `planning.json` to `execution.json` and change `newDomain` from `true` to `false` for the following results: our "New Use Case" has moved up to the discovery section and the NEW DOMAIN tag has disappeared

![usecase5](https://github.com/user-attachments/assets/e6d3d901-d830-49de-98c8-38b88676850a)
![usecase6](https://github.com/user-attachments/assets/f67bb10c-3bb9-483f-acec-aa50c1e24313)

#### How to Add a Member to the Leadership Team

1. Before we can add a new team member, we will need to add an image file for their headshot. The image can be any size, but must be square (500x500, 1000x1000, etc.). Add the image to the `codex-site/assets/img/headshots` folder and remember the name for later.

2. Navigate to `codex-site/content/leaders`. There should be one JSON file for each leader currently displayed on the Community page of the site

![leader0](https://github.com/user-attachments/assets/8d2624b6-8c0d-495f-800b-0f7527978770)
![leader1](https://github.com/user-attachments/assets/7f66cf16-2dc0-4bb4-9e60-a431349953f6)

3. To add a new leader we will need to create a new JSON file to represent them. The file can be named anything, but best practice is to name it after the team member (e.g. `firstnameLastname.json`)

4. In this file should be a single JSON object with the following 6 fields:

   1. `name`: Name of the team member. Should be a text string in quotation marks (`""`)
   2. `title`: Title of the team member (e.g. Program Director, etc.). Should be a text string in quotation marks (`""`)
   3. `sortPriority`: Order in which the team member will appear on the page from left to right. Should be a number between 1 and the number of team members
   4. `image`: The name of an image file to be used as the team member's headshot. This should be the image we added in Step 1.
   5. `image-alt`: Alternative text for the image that appears when hovered with the cursor or if the image fails to load. Should be descriptive text of the image in quotation marks (e.g. `"Headshot of [name]"`)
   6. `link`: A URL that will open in a tab when the user clicks on the team member's name. Should be a valid URL contained in quotation marks (`""`)

5. After adding the new JSON file to the `leaders` folder as described above, we should see our new team member on the Community page

![leader2](https://github.com/user-attachments/assets/75b29f9d-dcc0-4054-b219-2ee06b0f4f95)
![leader3](https://github.com/user-attachments/assets/dc5f2273-15db-40f7-850b-6e6de42080b9)

### Testing on Different Browsers/Screen Sizes

After making changes it is important to test that they look appropriate on different browsers and browser sizes. Most browsers will have a built in option for testing different screen sizes (e.g. half-screen, mobile, etc.)

Here is a resource on how to simulate different screen sizes in commonly used browsers: https://devtoolstips.org/tips/en/simulate-devices/