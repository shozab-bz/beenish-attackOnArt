<p align="center"><img src="img/mark-sm.png" width="90" alt="Attack on Art logo"></p>

<h1 align="center">Attack on Art, by Beenish Bukhari</h1>

<p align="center"><b><a href="https://shozab-bz.github.io/beenish-attackOnArt/">See the website</a></b></p>

<p align="center">
<img src="img/gilded-peacock.jpg" height="230" alt="Gilded Peacock">
<img src="img/rise-of-the-swan.jpg" height="230" alt="Rise of the Swan">
<img src="img/golden-bloom.jpg" height="230" alt="Golden Bloom">
</p>

Dear Beenish, this website is a gift, and it is yours if you want it. This page shows you how to put it online yourself. You don't need to download anything or write any code.

| | What you will do | Time |
|---|---|---|
| **[Part 1](#part-1-get-your-own-copy-online)** | Get your own copy online at a free test address | About 15 minutes |
| **[Part 2](#part-2-use-beenishbukhariart)** | Move it to beenishbukhari.art | Depends on who manages your domain |
| **[Part 3](#part-3-change-words-or-photos)** | Change words or photos whenever you like | A few minutes |

Use a laptop or computer if you can. **Part 1 does not touch your current website**, so you can try it safely.

## Part 1. Get your own copy online

You need two free accounts. **GitHub** stores the website's files (you are on GitHub now). **Netlify** shows them to the world.

1. Create a free account at [github.com/signup](https://github.com/signup) and confirm your email. Stay logged in.
2. Come back to this page and click this button:

   [![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/shozab-bz/beenish-attackOnArt)

3. Netlify asks you to connect to GitHub. Log in with your GitHub account and allow it. This lets Netlify save a copy of the website in **your** account.
4. It may ask for a name for your copy. `attack-on-art` is a good one. Leave everything else as it is, and continue with the save or deploy button.
5. Wait a minute or two. You get an address ending in `.netlify.app`. Click it to see your website.
6. New Netlify projects often start private. If you see **Make public**, click it. If not, open **Project configuration > General > Visitor access > Project visibility**, choose **public**, and click **Save**.
7. Open the address on your phone, using mobile data. If it appears, everyone can see it.

You can stop here for as long as you like.

## Part 2. Use beenishbukhari.art

> [!IMPORTANT]
> The new website replaces the old one at your address. The old one has an artist login page and the new one does not; you change it as shown in Part 3. First, save any photos or text that exist only on the old website.

Your address is already connected to a Netlify account. It probably belongs to whoever built your current website, unless they gave you the login.

### The easy way: ask the person who manages it

Copy this message and send it to them:

> Hi! I have a new website and would like it live on beenishbukhari.art. The files are here: https://github.com/shozab-bz/beenish-attackOnArt
>
> It is a plain static site with no build step. Could you please put it on my domain, and keep a backup of the old site? Could you also tell me where the domain is registered, and whether that account is in my name? Thank you!

### If you want to manage it yourself

Your website may be offline for a few hours during this. Finish Part 1 first.

1. Make sure you can log in to the company where the domain was bought. Do not continue without this.
2. If you use an email address ending in `@beenishbukhari.art`, get help first. These steps can stop that email working.
3. Ask the person with the old Netlify account to open **Domain management > Options > Remove domain**, and to delete the domain's Netlify DNS zone.
4. In your own Netlify project, open **Domain management > Add a domain > Add a domain you already own**. Type `beenishbukhari.art`, follow the prompts, and choose Netlify DNS.
5. Netlify shows you four name servers. Log in where the domain was bought, find **Nameservers**, and replace the old ones with these four.
6. Wait. It often takes a few hours, and can take up to two days.

If Netlify says the domain is "already managed by Netlify DNS on another team", the old account still holds it. Ask its owner again, or contact [Netlify support](https://www.netlify.com/support/).

## Part 3. Change words or photos

Do this in **your own copy** on GitHub, not on this page. Netlify updates your website by itself a minute or two after you save.

**Words**
1. Open `index.html` in your copy and click the pencil icon.
2. Press Ctrl+F (Cmd+F on a Mac) and find the words you want to change.
3. Change only the words. Leave everything inside `< >` signs alone.
4. Click **Commit changes**. That is GitHub's word for "save".

**Photos**
1. Give your new photo exactly the same name as the one it replaces, such as `golden-bloom.jpg`. Use a photo of the same shape.
2. Open the `img` folder in your copy, then **Add file > Upload files**.
3. Drop the photo in and click **Commit changes**.

**Undo a mistake:** in Netlify, open **Deploys**, click an older version that worked, then **Publish deploy**. Your website goes back straight away. Then correct the file on GitHub too.

Adding a completely new painting needs a little code, so ask someone who knows HTML. It is a small job for them.

## If something looks wrong

| What you see | What to do |
|---|---|
| You can see it, but friends can't | The project is still private. Do step 6 of Part 1. |
| A photo is missing | Its name must match the old one exactly, including small letters and `.jpg`. |
| The old website is still showing | Refresh, or open it in a private window. |
| "Not secure" warning | Normal just after moving a domain. If it lasts more than a day, contact Netlify support. |

**Stay safe:** never share your passwords, even with someone helping you. Keep the domain in your own name and renew it on time.

---

<details>
<summary>For developers</summary>

Plain HTML, CSS and vanilla JS with no build step. `index.html` is the whole site and `img/` holds the artwork and studio photos. All paths are relative, so any static host works: upload `index.html` and `img/` to the web root. An earlier version is on the `v1` branch.

</details>

All artworks and photos © Beenish Bukhari.
