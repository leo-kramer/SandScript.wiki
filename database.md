# Database Structure 🏦

## Users

<!-- Explain what every field in a user document does (especially focus on how it takes care of matches) -->

### Profile Information

De Name, Age, Gender, Interests, Language, Country en Photo behoort tot de informatie van een profiel.

### Account information

Username, email and password are used for registering an account. Username and password are also used to log in into an account. The username, email and password are put into the database after registering.

```js
const username = req.body.username
const email = req.body.email
const password = req.body.password
const hashedPassword = await bcrypt.hash(password, 10)
const user = {
  username,
  email,
  password: hashedPassword,
}

users.insertOne(user)
```

The username is then used to check if the typed in username at the login page is the same as the one in the database. If that's true, then the user can log in.

```js
const currentUser = await users.findOne({
  username: req.body.username,
})
```

### Matching

#### Liked and Disliked

Liked en disliked laten zien wie er zijn geliked en gedisliked door de gebruiker. Zo weten wij ook welke andere gebruikers de huidige gebruiker heeft gehad. Aangezien er wordt gezocht naar users waarvan de username zich niet bevindt in Liked en Disliked. Zie code snippet.

```javascript
const firstMatch = await users.findOne({
  ...filters,
  username: {
    $nin: [...currentUser.liked, ...currentUser.disliked],
    $not: { $eq: currentUser.username },
  },
})
```

Als de gebruiker op like klikt wordt de username ook gepushed naar liked in de db hetzelfde geldt voor disliked maar wordt de username naar disliked gepushed. Zie code snippet, wij hebben expres gebruik gemaakt van de usernames om zo onze data in de database overzichtelijk te houden vandaar dat wij ook geen objectId’s hebben gebruikt om te pushen.

```javascript
await users.updateOne(
  { username: currentUser.username }, // Update firstMatched db
  { $push: { liked: firstMatch.username } } // Add currentUser username to liked
)
```

#### LikedBy

De likedBy in de database is bedoeld om te weten door welke gebruikers de huidige gebruiker is geliked. Op deze manier wordt er ook gekeken of de gebruikers een match zijn. Dit wordt gedaan door na op de like geklikt te hebben, te kijken of de likedBy dezelfde username bevat net als die is geliked. Komen deze overeen is het een match. Zie code snippet.

```javascript
if (
  currentUser.liked.includes(firstMatch.username) &&
  currentUser.likedBy.includes(firstMatch.username)
) {
  // If firstMatch username is in the currentUser Liked and likedBy redirect to matched
  console.log('match')
  await users.updateOne(
    { username: currentUser.username }, // Update firstMatched db
    { $push: { matches: firstMatch.username } } // Add currentUser username to matches
  )

  await users.updateOne(
    { username: firstMatch.username }, // Update firstMatched db
    { $push: { matches: currentUser.username } } // Add currentUser username to matches
  )

  currentUser.matches.push(firstMatch.username)

  res.redirect('/match')
} else {
  // Else no match redirect to discover page
  console.log('geen match')
  res.redirect('/discover')
}
```

#### Matches

In de database hebben wij ook staan matches. In de matches worden alle matches getoond die de gebruikers hebben. De username’s van gebruikers komt terecht in de mastches doordat de code (zie code snippet) ervoor zorgt dat deze gepushed worden naar de juiste gebruiker. Dit gebeurd alleen als ze een match zijn.

```javascript
await users.updateOne(
  { username: currentUser.username }, // Update firstMatched db
  { $push: { matches: firstMatch.username } } // Add currentUser username to matches
)

await users.updateOne(
  { username: firstMatch.username }, // Update firstMatched db
  { $push: { matches: currentUser.username } } // Add currentUser username to matches
)
```

Dit doe ik ook zodat de matches van de gebruikers makkelijker ingeladen kunnen worden.

```javascript
const userMatches = await users
  .find({ username: { $in: currentUser.matches } })
  .toArray()
```

```ejs
<% userMatches.forEach((match)=> { %>
     <section class="matchable m-page">
       <article class="event-found">
           <div class="Photo">
             <img src="<%= match.photo %>" alt="Photo of user"/>
           </div>
           <div class="bio">
             <h2><%= match.name %></h2>
             <p>, <%= match.age %></p>
             <p>, <%= match.gender %></p>
             <p>, <%= match.country %></p>
             <p class="username"><%= match.username %></p>
           </div>
       </article>
   </section>
   <% }) %>
```

## Letters

The letters collection handles the drafts of the concept. In hindsight it would’ve been more optimal to have included these fields within the users collection since in terms of coding that made the process a bit more difficult.

Below you can see an example document of a letter or draft.

<img src="img/letterDocumentExample.png" width="700px">
 
### ObjectId
The ObjectId is utilised when a user wishes to edit a specific draft. When clicking on the draft item in the `drafts.ejs` page the following front-end code will send the ObjectId over to the page `letter.ejs`.

```ejs
<div class="draft-item">
                    <img
                        data-id="<%= draft._id %>"
                        src="/img/close-button.svg"
                        alt="Cancel"
                    />
                </div>
```

```javascript
const clickDraftItem = (e) => {
  const draftID = e.currentTarget.querySelector('img').getAttribute('data-id')
  console.log(draftID)
  window.location.href = `/editor/letter?draftID=${encodeURIComponent(draftID)}`
}
```

From there the back-end fetches draftID and uses it to find the specific draft when loading `letter.ejs`

### Author & Recipient

The author and recipient data is a direct connection between the users collection.
The author field is used to define the ownership of the draft that is created. Then when loading in `drafts.ejs` the only drafts that get loaded in are that of the author, i.e. the user that is logged in.

```javascript
const currentUser = req.session.user.username

let user = await dbController.userFromUsers('users', currentUser)
let draft = await dbController.draftsFromLetters('letters', user.username)

res.render('pages/drafts.ejs', {
  letters: draft,
})
```

For finding the recipient of a letter we use a similar method to what we used when editing a draft item. Except this time instead of reading the information of an attribute, we merely read the innerHTML that EJS prints out in the matchlist on the page `match.ejs`. By adding their username in the URL of `letter.ejs`, we can grab that bit of text to search up the profile of the recipient.

```javascript
const matchID = req.query.matchID
const matchUser = decodeURIComponent(matchID).trim()

req.session.matchUser = matchUser

console.log(matchUser)

let recipientProfile = await dbController.userFromUsers('users', matchUser)
```

Now that we have both the information of the recipient and author we push that information into the letter document when creating a draft. From that moment on we can just directly fetch their information from that document instead of having to search up in the users collection.

### Text & Signed & Date

The text is fetched by bodyParser and by grabbing the innerHTML of the Quill text editor. For signed a simple text input is used and the date is merely recorded by MongoDB itself. The date is kept at its purest form since in EJS we format it by locale. This way depending on the location of the user the date will print out accordingly making it more user-friendly.

```javascript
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
