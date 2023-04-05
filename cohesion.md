# Client-side Cohesion 💞
The **register** feature takes care of the account creation and hashing of the user’s passwords (it also takes care of un-hashing them). Once the account is created the log in feature allows user to access their newly created account.

The **log in** feature allows the user to access their account, which in turn allows access to all other features. Additionally, the user can edit their account information.

The **matching** feature uses the accounts that have been registered through the register feature and displays these to the user that is logged in. It tracks which accounts have liked the user, which accounts the user has liked, and if two accounts have liked each other it registers them as matches. Those matches then get displayed in a list.

The **filtering** feature allows for filtering and sorting of matches. The filtering happens when the user can see all users they are not yet matched with (essentially the `discover` page where they can like and dislike profiles, these profiles can be filtered). Then once a match is made, in the match overview the user can sort their match list.

The **drafts** feature handles the creation of a letter. Once a match is made and the user clicks on one of their profiles within the match list, they will reach the text-editor. Within that page they can write and style their letter. If they wish to continue writing their letter later they can exit the page through clicking the buttons available which will then create a draft. This draft can then be updated and deleted. Finally, when the user heads to the bottle page they can send their bottle, which will send them back to the home page.
