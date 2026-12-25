<picture>
  <source media="(max-width: 600px)" srcset="assets/hero-phone.webp">
  <img src="assets/hero-wide.webp" width="100%" alt="Akshaya Bhavika. I build machine learning models and real-time embedded systems. An ivory and gold robot version of me waves, walks and jumps.">
</picture>

## Projects

### [Airline Tweet Sentiment](https://github.com/akshayabhavika153/airline-tweet-sentiment)

<a href="https://github.com/akshayabhavika153/airline-tweet-sentiment">
<picture>
  <source media="(max-width: 600px)" srcset="assets/tweets-phone.svg">
  <img src="assets/tweets-wide.svg" width="100%" alt="Complaints mislabelled as neutral fell from 548 to 136 after fine-tuning.">
</picture>
</a>

I fine-tuned RoBERTa to label tweets to US airlines as negative, neutral or positive. The project also replays the tweets in order and raises an alert when complaints spike. I trained it on the earlier days and tested it on 4,559 later tweets: 84% accuracy, up from 76% with the pre-trained model.

`Python` `PyTorch` `Transformers` `scikit-learn` `Gradio`

### [Crop Yield Prediction for Indian States](https://github.com/akshayabhavika153/crop-yield-prediction-india)

<a href="https://github.com/akshayabhavika153/crop-yield-prediction-india">
<picture>
  <source media="(max-width: 600px)" srcset="assets/crops-phone.svg">
  <img src="assets/crops-wide.svg" width="100%" alt="Median forecast error by year, 2008 to 2019. XGBoost stays between 10% and 14%, while the crop-median baseline stays between 33% and 35%.">
</picture>
</a>

Forecasts yields for 55 crops in 30 states using only what is known before harvest, with an 80% range for each forecast. It is a rebuild of our published paper. I found data leakage behind the first version's headline score and fixed it.

`Python` `XGBoost` `scikit-learn` `Streamlit`

### [Haptic Navigation Vest](https://github.com/akshayabhavika153/ENG5220-Real-Time-Embedded-Programming_Haptic_Navigation_Vest)

<a href="https://github.com/akshayabhavika153/ENG5220-Real-Time-Embedded-Programming_Haptic_Navigation_Vest">
<picture>
  <source media="(max-width: 600px)" srcset="assets/vest-phone.svg">
  <img src="assets/vest-wide.svg" width="100%" alt="A vest with a LiDAR sensor detects an obstacle ahead and vibrates once it is within 1 metre.">
</picture>
</a>

A vest for visually impaired people. LiDAR picks up obstacles, a motion sensor picks up falls, and the vest warns the wearer with vibration motors and a buzzer. Five of us built it for the Real-Time Embedded Programming course at the University of Glasgow.

`C++` `Raspberry Pi` `I2C` `GPIO` `CMake`

## Publication

**Predicting Annual Crop Yields in India's States: Leveraging XGBoost Techniques for a Web-Based Machine Learning Model**<br>
Deepika K, G Samaira, B. Akshaya Bhavika, Reyyi Kusum. *International Journal for Research Trends and Innovation*, March 2025.
