# Section 15: OAuth Scopes. ✅

OAuth Scopes.

# What I Learned.

# The Purpose of OAuth Scopes. ✅

- **Scope** is application way to ask certain area **for permission** in software. 
    - Without **scopes**, **all access** for certain API would be **handled in one go**!
        - **Writes** and **reads** could be separated!

<div 
align="center"/>
    <img 
    src="Scope_Are_Way_To_Ask_Access.PNG" 
    alt="The Nuts and Bolts of OAuth 2.0." 
    width="600"
    />
</div>

1. **Scopes** are **OAuth** way to ask permissions!
    - To limited amount of permissions!

<div 
align="center"/>
    <img 
    src="Scopes_Being_Asked.PNG" 
    alt="The Nuts and Bolts of OAuth 2.0." 
    width="600"
    />
</div>

1. One can see scope being asked!
    - **Access Token** is used with these **scopes**!

<div 
align="center"/>
    <img 
    src="Different_Roles.PNG" 
    alt="The Nuts and Bolts of OAuth 2.0." 
    width="600"
    />
</div>

1. In API there can be multiple roles for users!

# Defining Scopes for your API. ✅

<div 
align="center"/>
    <img 
    src="Scopes_Values_Are_Just_Strings.PNG" 
    alt="The Nuts and Bolts of OAuth 2.0." 
    width="600"
    />
</div>

1. `scope`:s are just **string**!
    - API's need to process these.

<div 
align="center"/>
    <img 
    src="Github_Uses_Scopes.PNG" 
    alt="The Nuts and Bolts of OAuth 2.0." 
    width="600"
    />
</div>

1. It's up to provider to define these **scope names**.
    - **GitHub** uses these short names, with underscore there!

<div 
align="center"/>
    <img 
    src="Naming_Of_Scopes.PNG" 
    alt="The Nuts and Bolts of OAuth 2.0." 
    width="600"
    />
</div>

1. It's up to application developer to define, how to name the **scopes**!

<div 
align="center"/>
    <img 
    src="Read_And_Write_Bare_Minimum.PNG" 
    alt="The Nuts and Bolts of OAuth 2.0." 
    width="600"
    />
</div>

1. The bare **minimum** of **scopes** to defines!
    - There can be more, but these **should be** bare minimum!

<div 
align="center"/>
    <img 
    src="Scopes_For_Apis.PNG" 
    alt="The Nuts and Bolts of OAuth 2.0." 
    width="600"
    />
</div>

1. Once scope is provided in **URL** → There will be **prompt to user** → The **scope** is **hashed** into the **token**!

- Another good use case is restricting **sensitive information** for you API!

<div 
align="center"/>
    <img 
    src="Restricting_Access_Use_Case.PNG" 
    alt="The Nuts and Bolts of OAuth 2.0." 
    width="600"
    />
</div>

1. Some API methods could restrict the returned data for user!

<div 
align="center"/>
    <img 
    src="Segmenting_Information_For_The_Api.PNG" 
    alt="The Nuts and Bolts of OAuth 2.0." 
    width="600"
    />
</div>

1. Google has multiple API's. These are unrelated, except can share shard database! *Gmail API*, *YouTube API* and *others*!
    - Every **API**'s has their **own scope**, not just **one global** `write` and `read` scope for all Googles **API**'s!

<div 
align="center"/>
    <img 
    src="Bussiness_Idea_Adding_Scope_For_Charging_User.PNG" 
    alt="The Nuts and Bolts of OAuth 2.0." 
    width="600"
    />
</div>

1. There could be scope for business charges!
    - If, there is action that will be **charge** money from the user, it should be **promoted**!
        - Therefore, **scope** for this type of action is **recommended**!

# Prompting the User for Consent. ✅

<div 
align="center"/>
    <img 
    src="Consent_Screen.PNG" 
    alt="The Nuts and Bolts of OAuth 2.0." 
    width="600"
    />
</div>

1. We need to make sure that **consents** are clearly described to the **user**, before proceeding!

<div 
align="center"/>
    <img 
    src="Example_Of_Clear_Scope_Defination.PNG" 
    alt="The Nuts and Bolts of OAuth 2.0." 
    width="600"
    />
</div>

1. Example of **GitHub**, which is **clearly** defining the scopes, which is **clearly explaining**, to what the **access is granted** for the user!
    - Here is `Private email addresses`!
    - Here is `Private profile information`!
    - Here is `Followers`!

<div 
align="center"/>
    <img 
    src="Oauth_Server_Describing_The_Roles_For_Clarity.PNG" 
    alt="The Nuts and Bolts of OAuth 2.0." 
    width="600"
    />
</div>

1. It's important for define for the **Oath server**, what the particular **scope** is doing! 

> [!NOTE]
>  📝 For the **API consumer**, there is **no** need for the **promoting** of user for **scope permissions**! 📝
>   - These are just for the **3rd** party user, which should be promoted!

<div 
align="center"/>
    <img 
    src="Define_The_Scope_Rightly.PNG" 
    alt="The Nuts and Bolts of OAuth 2.0." 
    width="600"
    />
</div>

1. We want to **clearly**, **not the overwhelm** user with **scope** prompts.
    - Rather than keep the scope tight and descriptive!

# Assignment 09: Enforce Scopes in your API. ✅

<details>
<summary 
alt="Assignment 09 enforce scopes in your API details here!" 
id="Assignment_09_Enforce_Scopes_In_Your_API?trk=public_profile_see-credential"
open="true"
/> 
<b>Assignment 09: Enforce Scopes in your API! My Answer!</b> </summary>

<div 
align="center"
/>
    <img 
    src="Enforce_Scopes_In_Your_API_Exericise.PNG"
    alt="Enforce scopes in your API exericise!" 
    width="600"
    />
</div>

1. There is the [link](https://oauth.school/exercise/scopes)!

- **Question 1:** What scopes are you thinking about creating for your own API?
    - **Answer:** Below:
    ```Yaml
    Scope to be defined such as : create, update, delete and read. It could also be session based on time bound.
    ```
</details>