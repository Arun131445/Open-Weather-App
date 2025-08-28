# 🌤️ Weather App

A simple **Weather Application** built with HTML, CSS, and JavaScript that fetches real-time weather data using the [OpenWeatherMap API](https://openweathermap.org/).

---

## 🚀 Features
- Search for weather by **city name**
- Displays:
  - 🌡️ Temperature
  - 🌆 City Name
  - 💧 Humidity
  - 🌬️ Wind Speed
  - Dynamic weather icons (Clear, Clouds, Rain, Drizzle, Mist)
- Shows **error message** for invalid city names
- Responsive and clean UI

---

## 🛠️ Technologies Used
- HTML5
- CSS3
- JavaScript (ES6)
- OpenWeatherMap API

---

## 📂 Project Structure
WeatherApp/
│── index.html
│── style.css
│── app.js
│── images/ # All weather and UI icons
│ ├── search.png
│ ├── mist.png
│ ├── clear.png
│ ├── clouds.png
│ ├── rain.png
│ ├── drizzle.png
│ ├── humidity.png
│ ├── wind.png
│── README.md

yaml
Copy code

---

## ⚡ How to Use
1. Clone or download this repository
2. Open `index.html` in your browser
3. Enter a city name in the search bar and click the **search button**  
4. See weather details displayed dynamically

---

## 🔑 API Key Notice
- This project uses the **OpenWeatherMap API**.  
- For security, the **real API key is not included** in this repository.  
- To run locally, users need to:
  1. Get a free API key from [OpenWeatherMap](https://home.openweathermap.org/users/sign_up)  
  2. Open `app.js` and replace:
     ```js
     const apiKey = "YOUR_API_KEY_HERE";
     ```
  3. Save and refresh the app in the browser

---

## 📜 License
This project is open source and available under the [MIT License](LICENSE).