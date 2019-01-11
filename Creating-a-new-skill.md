First off, you need to install [Rasa NLU](https://rasa.com) and Tensorflow - details about installation [here](https://rasa.com/docs/nlu/installation/).

    pip install rasa_nlu
    pip install rasa_nlu[tensorflow]

To create a new development skill, run

    niles dev:new yourskillname
