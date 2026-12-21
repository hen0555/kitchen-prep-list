# Putting the prep list online

About 15 minutes, once. You need a Google account. A computer is easiest, especially for Part C.

## Part A: Make the database (Firebase, free)

1. Go to **console.firebase.google.com** and sign in with Google.
2. Click **Create a project**. Name it something like `kitchen-prep`. You can turn Google Analytics off. Click **Create**.
3. In the left menu open **Build → Authentication**, then click **Get started**. On the **Sign-in method** tab, choose **Anonymous**, switch it **on** and click **Save**.
4. Open **Build → Firestore Database** and click **Create database**. Pick the location closest to you, choose **Start in production mode**, then click **Create**.
5. Still in Firestore, open the **Rules** tab. Delete what's there, paste in everything from the file `firestore.rules`, then click **Publish**.
6. Open the **Data** tab and click **Start collection**:
   - Collection ID: `secret`
   - Document ID: `pins`
   - Add a field `kitchen`, type **string**, with the PIN your cooks will use (for example `4821`).
   - Add a field `manager`, type **string**, with a different PIN only for managers.
   - Click **Save**.

## Part B: Connect the app to the database

7. Click the **gear icon → Project settings**. Under **Your apps**, click the **</>** (Web) icon. Name it `prep-list` and click **Register app**. Leave "Firebase Hosting" unticked.
8. You'll see a block of code with `apiKey`, `authDomain`, `projectId` and `appId`. Open `firebase-config.js` in a text editor and replace the four `PASTE_...` values with yours.
   You can also just send those four values to Claude and it will fill the file in for you. They are safe to share: access is controlled by your PINs.

## Part C: Put it on the web (pick one)

### Option 1: Netlify Drop (no installing anything, needs a computer)
1. Make a free account at **app.netlify.com** first, so the site doesn't expire.
2. Go to **app.netlify.com/drop** and drag the whole `web` folder onto the page.
3. You get a link like `https://something.netlify.app`. Under **Site configuration → Change site name** you can rename it, for example `yourkitchen-prep.netlify.app`.
4. Send that link to your team.

### Option 2: Firebase Hosting (link like `kitchen-prep.web.app`)
On a computer with Node.js installed, open a terminal in the `web` folder and run:
```
npm install -g firebase-tools
firebase login
firebase use --add        (pick your project)
firebase deploy
```
The last command prints your link. It also publishes the security rules.

## Using it

- **Joining:** everyone opens the link, types their name and the kitchen PIN, and they're in. Managers tick "I'm a manager" and also enter the manager PIN, which lets them edit recipes, video links and pars.
- **Home screen on iPhone:** open the link in Safari, tap **Share → Add to Home Screen**. It then opens full screen like an app.
- **Shared tablet or phone:** tap **Switch user** at the top before handing it to the next person.
- **Changing the PIN:** edit the `kitchen` field in Firestore under `secret/pins`. People who already joined stay in. To remove someone, delete their document under `members` in Firestore.
- **Changing items later:** when Claude updates the item list, re-upload the `web` folder the same way (drag it onto Netlify again, or run `firebase deploy`).

## Not in the web version (yet)

- **Video uploads:** paste a video link instead (YouTube, Google Drive and so on). Uploading files needs Firebase's paid storage plan.

## If something goes wrong

- **"Setup needed" bar at the top:** `firebase-config.js` still has the `PASTE_` values.
- **"That PIN is wrong" with the right PIN:** check that the `kitchen` field is type **string**, not number, and that the rules from step 5 were published.
- **"Couldn't sign in":** Anonymous sign-in isn't turned on (step 3).
