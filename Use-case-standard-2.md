## 🔗 Related Issues
- ◀️ Prior Step: For first-time user, #54
- ▶️ Next Steps: 
   - #30
   - For first time user, #36
- Related Step: #34


## 😄 User Story
- #8 

## 📷 Wireframe
- [Email](https://docs.google.com/presentation/d/1hAwkdvy7Hrz4NUR3G0ovWQf9gj_EEfoFjC0Q9JFQNEg/edit#slide=id.ge2d49194b1_0_1)
- [Password](https://docs.google.com/presentation/d/1hAwkdvy7Hrz4NUR3G0ovWQf9gj_EEfoFjC0Q9JFQNEg/edit#slide=id.ge2d49194b1_0_14)
##  📝  UI Mockup
**Desktop View**
- [Email](https://docs.google.com/presentation/d/1DGdXoQiyn28-UuwPYF9jywLNkBCsXivHz26RKelDKwM/edit#slide=id.ge3d8633859_1_293)
- [Password](https://docs.google.com/presentation/d/1DGdXoQiyn28-UuwPYF9jywLNkBCsXivHz26RKelDKwM/edit#slide=id.ge4d417c5cc_0_9)
- [Error state](https://docs.google.com/presentation/d/1DGdXoQiyn28-UuwPYF9jywLNkBCsXivHz26RKelDKwM/edit#slide=id.ge4d417c5cc_0_67)

**Mobile Rensponsive View**
- [Email](https://docs.google.com/presentation/d/1DGdXoQiyn28-UuwPYF9jywLNkBCsXivHz26RKelDKwM/edit#slide=id.ge4d417c5cc_0_219)
- [Password](https://docs.google.com/presentation/d/1DGdXoQiyn28-UuwPYF9jywLNkBCsXivHz26RKelDKwM/edit#slide=id.ge4d417c5cc_0_234)

## 📜 Workflow
Action | Result | Screen 
-- | -- | --
User enters URL  | Goes to login screen | <img src = "https://user-images.githubusercontent.com/34859259/125734934-09385871-22b4-4aa2-9420-573dedc0921e.png" width = 200>
User enters email, clicks on `CONTINUE` | Valid user ID > user goes to next step | <img src = "https://user-images.githubusercontent.com/34859259/125734408-ea354c60-ef95-4d97-8e8f-f76524053c18.png" width = 200>
User enters password, clicks on `LOGIN` | Valid password > user logs in; goes to #30 | See #30 | See #30

## ❗ Logic, Validation and Messages
### Email
- Once user starts typing, check for format match. As long as format does not match email, show error message `Please enter a valid email`
- `CONTINUE` button highlighted only when email with valid format has been entered
- If email does not exist in user master, account is inactive, or account has been delete, then show, `Email address does not exist in the system. Please contact your administrator` 

### Password
- `Incorrect password, please retry`
- No limit of number of re-attempts
- `Login` button becomes active only if user types at least 8 characters in the password field

### First-time login flow > password reset
- See #36. Includes password rules