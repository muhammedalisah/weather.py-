# weather.py-
README.md
def get_weather(city):
    url = f"{BASE_URL}?q={city}&appid={API_KEY}&units=metric&lang=tr"
    response = requests.get(url)
    if response.status_code == 200:
        data = response.json()
        print(f"{city} için hava durumu:")
        print(f"Sıcaklık: {data['main']['temp']}°C")
        print(f"Durum: {data['weather'][0]['description']}")
    else:
        print("Hava durumu alınamadı. Şehri doğru yazdığınızdan emin olun.")

if __name__ == "__main__":
    if len(sys.argv) > 1:
        city = " ".join(sys.argv[1:])
        get_weather(city)
    else:
        print("Kullanım: python weather.py Istanbul")

.
