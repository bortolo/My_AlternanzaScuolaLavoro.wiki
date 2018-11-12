# Exercises for ASL
## Language translator and language identifier with NodeRed
In this [folder](https://github.com/bortolo/My_AlternanzaScuolaLavoro/tree/master/Esercizio%20Nodered%20-%20Language%20translator%20e%20identify) you can find all the useful files to run a nice exercise with Watson language translator. We used the coding framework node-red and in order to run the exercise you have to:
* setup a node-red environment with also the Watson toolkit of node-red blocks (see this [guide](https://nodered.org/docs/platforms/bluemix))
* create a Watson assistant service on IBM Cloud
* create a Watson Language translator service on IBM Cloud
* create a telegram chatbot (see this [guide](https://www.youtube.com/watch?v=XVvU7QGdQP8))

Once you have created your environment just import the node-red json [file](https://github.com/bortolo/My_AlternanzaScuolaLavoro/blob/master/Esercizio%20Nodered%20-%20Language%20translator%20e%20identify/Esercizio%20Nodered%20-%20Watson%20Language%20translator%20e%20identify.json) into the node-red dashboard and upload the json [file](https://github.com/bortolo/My_AlternanzaScuolaLavoro/blob/master/Esercizio%20Nodered%20-%20Language%20translator%20e%20identify/Skill%20per%20watson%20assistant.json) in your Watson assistant workspace/skill.

Then you have to update all the api links and password to the services (chatbot, Watson Assistante and Language translator) in order to run the app.

Enjoy!