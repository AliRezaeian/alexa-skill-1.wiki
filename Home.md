# Alexa Skill

## Introduction:

The goal is to talk to Alexa and have your database table (DynamoDB) update the field with what you told Alexa.

[Image of the architecture]

1. Build the Alexa Interaction Model (the front-end) on developer.amazon.com.
2. Build the back-end functionality using a Node.js lambda function on aws.amazon.com. Point the front-end to the back-end.
3. Set up a database that will store information about what user asked for.
4. Connect the back-end lambda function to the database so that the command you speak to Alexa is stored in the database.

## Before you Begin
You will need an Amazon Echo, an account with [developer.amazon.com](http://developer.amazon.com/) and an account with [aws.amazon.com](http://aws.amazon.com/).

Go to [developer.amazon.com](http://developer.amazon.com/) and [aws.amazon.com](http://aws.amazon.com/) and sign up with the same email address that you’ve registered your Amazon Echo with.

When signing up for AWS, choose the free Basic plan. Building, deploying and testing your solution is all covered by the free plan.

[Image]

## Building the Alexa Interaction Model

The requests the skill can handle (for example, plan a trip, get a fact, turn on a light, find and play video content).
The words the user can say to invoke those requests:
"Alexa, tell plan my trip I want to go to Seattle"
"Alexa, ask cat facts for a fact"
"Alexa, turn on the living room lights"
"Alexa, play Manchester by the Sea"

For the custom model, you define the requests (intents) and the words (sample utterances) yourself. Your code then determines how your skill handles each intent.

## Create a New Skill

1. Go to [developer.amazon.com/alexa](https://developer.amazon.com/alexa).
2. Click **Your Alexa Consoles** and then click **Skills**. This opens the developer console and displays any skills you have already created.
3. Click **Create Skill**.
4. Enter the **Skill name** "MyAlexaSkill".
   * **Skill name**: This is the name customers will see when you publish the skill. You can edit this name later on the Distribution page.
   * **Default language**: You can add additional languages to the skill later.
5. Click the **Custom** model.
6. Click **Create skill**.
7. Select **Start from scratch** to create a new blank skill, then click **Choose**.

![](https://github.com/AliRezaeian/alexa-skill-1/blob/master/images/createskill1.png?raw=true)

Start by going to [developer.amazon.com](http://developer.amazon.com/), sign-in, and click the Alexa tab, you should see this page:

[Image]

On the Alexa Skills Kit tile, click the Get Started button, it should take you here:

[Image]

Click the Add a New Skill button to start setting up your Alexa skill:

[Image]

As you can see, I’ve already filled in the **Name** and the **Invocation Name** of the skill. The Invocation Name is what you use to start the skill when talking to Alexa. For instance: “Alexa, open dog pictures”.
You can of course use other values, but these values will be used throughout the tutorial. Your skill won’t be made available to the public, this is only for testing on your device, so don’t overthink the names at this stage, you can always change them later.
Fill in the name and the invocation name, leave the other settings as shown, and click the gray Save button to get to the next screen:

[Image]

You should now have a green checkmark next to the **Skill Information**, which means you’ve successfully completed the first small step. Hit the yellow **Next** button at the bottom of the page to go to the **Interaction Model**:

[Image]