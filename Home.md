Welcome to the Simple-Personal-Assistant wiki!
**Home Page: Overview & Features**
This page provides a quick summary of what the project is and its current capabilities. 

**Project Overview**
The Simple Personal Assistant Chatbot is a foundational Natural Language Processing (NLP) project built in Python. It uses a Bag-of- Words (Bow) approach combined with Logistic Regression to classify user input into distinct categories (Intents) and trigger corresponding dynamic actions. 

***

**Key Features**

**Intent Classification**: Uses a trained model to classify user input into 6+ distinct intents (e.g., greeting, check_time, set_reminder). 

**Contextual Actions**: Triggers Python functions for real-time tasks, such as: 
* **Time Check**: Provides the current system time using the datetime library. 
* **Reminders**: Extracts task and time information using Regular Expressions (re). 
* **External Data**: Fetches real-time weather data using the OpenWeatherMap API and the requests library. 

**Scalable Architecture**: Designed with clear separation between training data (intents.json) and core logic (assistant.py). 

**Technologies Used**
* **Python 3.x**
* **Scikit-learn:** For the classification model (Logistic Regression, TfidfVectorizer). 
* **NLTK (Natural Language Toolkit)**: For tokenization and language processing. 
* **Requests**: For external API calls (e.g., OpenWeatherMap). 

***

**Setup & Running**

This page details the environment setup and execution steps for the end-user. 

**1. Requirements**
* Git 
* Python 3.x 
* Internet connection (for API calls and NLTK data download) 

**2. Installation and Environment Setup Run these commands in your terminal:**

**a. Clone the Repository:**
Bash 
> > > git clone https://github.com/NasimCZD/Simple-Personal-Assistant.wiki.git cd Simple-Personal-Assistant 

**b. Create and Activate Virtual Environment:**
Bash 
> > > python -m venv chatbot_env 
> > > chatbot_env\Scripts\activate 

**c. Install Dependencies:**
Bash 
> > > pip install scikit-learn numpy nltk requests 

***

**d. Download NLTK Resources:** The system requires the punkt and wordnet corpus. 
Bash 

> > > python 

> > > import nltk 

> > > download_dir = "nltk_data" # Creates a local folder for NLTK data 

> > > nltk.download('punkt', download_dir=download_dir) 

> > > nltk.download('wordnet', download_dir=download_dir) 

> > > exit() 

**3. Execution**

1. Ensure you have added your OpenWeatherMap API Key to the WEATHER_API_KEY variable in assistant.py. 
2. Run the main script: 
 Bash 
> > > python assistant.py 

**4. Test Phrases**

**Intent**>> > > > > > **Example Phrase**> > > > > > > > > > > > **Expected Result**

greeting> > > > > > > Hi> > > > > > > > > > > > > > > > > > > > there A friendly response. 

check_time> > > > > > What time is it> > > > > > > > > > > > > >Current system time. 

set_reminder> > > > > Remind me to check email at 2pm> > > > > >A reminder confirmation. 

check_weather> > > > >Weather in London> > > > > > > > > > > > >Real- time weather data for London. 



***

**Architecture & Model Details**

This page focuses on the technical implementation for a developer expanding the project. 

**1. Data Flow** 

**a.Input:** User types a sentence into the terminal. 

**b. Vectorization:** The sentence is transformed using the loaded _TfidfVectorizer _(trained on _intents.json_). 

**c. Prediction:** The vector is fed into the Logistic Regression model, which outputs a confidence score for each intent. 

**d. Action:** The highest-scoring intent (_tag_) is matched. 

If the intent is simple _(greeting)_, a random response from _intents.json_ is returned. 

If the intent is complex _(check_time)_, the corresponding Python function is executed, and its output is returned. 

**2. Model Configuration (_assistant.py_)** The current classification model is configured as follows: 
Python 
> > > model = Logistic Regression (solver='lbfgs', random_state=0, max_iter=200, C=2.0) 

_Logistic Regression_: A fast, robust choice for multi-class text classification with limited data. 

_solver='lbfgs'_: Recommended for multi-class problems. 

_C=2.0_: The inverse of regularization strength. This slightly higher-than-default value was chosen during tuning to improve pattern recognition on the small training set. 

**3. Intents Configuration (_intents.json_)** To add a new feature, you must: 

* Add a new JSON object under the intents list with a unique "tag". 

* Provide at least 5-10 varied "patterns" (phrases the user might say). 

* If the intent requires a dynamic action, ensure the corresponding elif block is added to the get_response function in assistant.py. 


***

**Future Expansion Ideas**
 
**Multi-Turn Dialogue:** Implement a last_intent variable to manage conversational context. 

**Error Handling:** Use confidence tiers to ask clarifying questions instead of defaulting to "I don't understand." 

**Database Integration:** Switch add_note and set_reminder from file I/O to a SQLite database for persistence and querying. 

Now that the wiki content is ready, we can discuss integrating the project with an API, which will be our first step in making the chatbot accessible outside of the command 
line. 
Are you ready to discuss turning your chatbot into a web API? 
***
