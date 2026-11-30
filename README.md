# NetScan Dashboard

[![Python](https://img.shields.io/badge/Python-3.7%2B-18181b?style=flat-square)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-2.0%2B-18181b?style=flat-square)](https://flask.palletsprojects.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-18181b?style=flat-square)](LICENSE)

Yerel ağdaki cihazları, açık portları ve servis bilgilerini Nmap üzerinden tarayıp web arayüzünde listeleyen Flask uygulaması.

## Özellikler

- IP ve port aralığına göre Nmap taraması
- Cihaz hostname/IP ve açık port listesi
- Plotly ile port dağılım grafiği
- Tarama sonuçlarını CSV olarak dışa aktarma
- Bootstrap 4 arayüzü

## Gereksinimler

- Python 3.7+
- Nmap (sistemde kurulu ve `PATH` üzerinde erişilebilir olmalı)

## Kurulum

```bash
git clone https://github.com/duhanguler/netscan-flask.git
cd netscan-flask
pip install -r requirements.txt
python app.py
```

## Lisans

[MIT](LICENSE)
