# Database Structure 🏦
## Users
<!-- Explain what every field in a user document does (especially focus on how it takes care of matches) -->

### Profile Information
<!-- age, name, gender, interests, language, country, photo -->

### Account information
<!-- username, password, email -->

### Matching
<!-- Liked, disliked, likedby, matches -->

## Letters
The letters collection handles the drafts of the concept. In hindsight it would’ve been more optimal to have included these fields within the users collection since in terms of coding that made the process a bit more difficult.

Below you can see an example document of a letter or draft.

<img src="img/letterDocumentExample.png" width="700px">
 
### ObjectId
The ObjectId is utilised when a user wishes to edit a specific draft. When clicking on the draft item in the `drafts.ejs` page the following front-end code will send the ObjectId over to the page `letter.ejs`.

HTML
```
<div class="draft-item">
                    <img
                        data-id="<%= draft._id %>"
                        src="/img/close-button.svg"
                        alt="Cancel"
                    />
                </div>
``` 

JavaScript
```
const clickDraftItem = (e) => {
    const draftID = e.currentTarget.querySelector("img").getAttribute("data-id")
    console.log(draftID)
    window.location.href = `/editor/letter?draftID=${encodeURIComponent(
        draftID
    )}`
}

```

From there the back-end fetches draftID and uses it to find the specific draft when loading `letter.ejs`

### Author & Recipient
The author and recipient data is a direct connection between the users collection.
The author field is used to define the ownership of the draft that is created. Then when loading in `drafts.ejs` the only drafts that get loaded in are that of the author, i.e. the user that is logged in.

```
const currentUser = req.session.user.username

let user = await dbController.userFromUsers("users", currentUser)
        let draft = await dbController.draftsFromLetters(
            "letters",
            user.username
        )

        res.render("pages/drafts.ejs", {
            letters: draft,
        })
```

For finding the recipient of a letter we use a similar method to what we used when editing a draft item. Except this time instead of reading the information of an attribute, we merely read the innerHTML that EJS prints out in the matchlist on the page `match.ejs`. By adding their username in the URL of `letter.ejs`, we can grab that bit of text to search up the profile of the recipient.

```
const matchID = req.query.matchID
        const matchUser = decodeURIComponent(matchID).trim()

        req.session.matchUser = matchUser

        console.log(matchUser)

        let recipientProfile = await dbController.userFromUsers(
            "users",
            matchUser
        )
```

Now that we have both the information of the recipient and author we push that information into the letter document when creating a draft. From that moment on we can just directly fetch their information from that document instead of having to search up in the users collection.

### Text & Signed & Date
The text is fetched by bodyParser and by grabbing the innerHTML of the Quill text editor. For signed a simple text input is used and the date is merely recorded by MongoDB itself. The date is kept at its purest form since in EJS we format it by locale. This way depending on the location of the user the date will print out accordingly making it more user-friendly.

```
async function createDraft(
    collection,
    currentUser,
    matchUsername,
    content,
    input
) {
    const create = {
        author: currentUser,
        recipient: matchUsername,
        text: content,
        signed: input,
        dateUpdated: new Date(),
    }

    await collection.insertOne(create)
}
``` 