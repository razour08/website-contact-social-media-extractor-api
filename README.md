# Website Contact & Social Media Extractor API 🚀

[![Subscribe on RapidAPI](https://img.shields.io/badge/RapidAPI-Subscribe-blue?style=for-the-badge&logo=rapid&logoColor=white)](https://rapidapi.com/mrramzi1987/api/website-contact-and-social-media-extractor)
[![Subscribe on Zyla Labs](https://img.shields.io/badge/Zyla_Labs-Subscribe-teal?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAACXBIWXMAAAsTAAALEwEAmpwYAAAAWklEQVQ4y2NgGAVHGBgYGBhQDfiPwv+hGGwAp2G4DGBiYmKAGsBwGIDLMHQDAwMDw38U/g/FUIuQA1gNYDgMwGUYupmBgYHhPwr/h2KoRcgBrAYwHAbgMgzdDAC/7Bw1jC+k/AAAAABJRU5ErkJggg==)](https://zylalabs.com/api-marketplace/other/website+contact+and+social+media+extractor+api/12977#Info)
[![API Status](https://img.shields.io/website?url=https%3A%2F%2Fapi.ramzi-net.tk%2Fextract&style=for-the-badge&label=Service%20Status)](https://status.ramzi-net.tk)

A high-speed, secure, and production-ready **Email, Phone, and Social Media Extractor API** for developers, startups, and marketing automation systems. Quickly crawl any website and extract valuable contact information and social profiles for CRM enrichment, lead generation, and market research.

---

## ⚡ Main Features

*   **Ultra-Fast Parallel Crawling:** Powered by asynchronous scraping engine visiting and analyzing pages concurrently.
*   **Comprehensive Data Extraction:**
    *   **Emails:** Validated email addresses found on pages.
    *   **Phone Numbers:** General and mobile telephone numbers.
    *   **Social Profiles:** Facebook, Instagram, LinkedIn, YouTube, Twitter/X, Pinterest, TikTok, and GitHub links.
*   **SSRF Protection:** Built-in security layers block requests to private or local network IP addresses to protect target infrastructure.
*   **Caching Engine:** 24-hour smart cache for ultra-low latency on repeating queries.

---

## 🛣️ API Endpoints

### Extract Contact Data

```http
GET /extract
```

#### Query Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `url` | `string` | **Yes** | The absolute URL of the website to scrape (e.g., `https://example.com`). |

---

## 💻 Code Examples

### 1. RapidAPI integration

#### cURL
```bash
curl --request GET \
  --url 'https://website-contact-and-social-media-extractor.p.rapidapi.com/extract?url=https%3A%2F%2Fexample.com' \
  --header 'x-rapidapi-host: website-contact-and-social-media-extractor.p.rapidapi.com' \
  --header 'x-rapidapi-key: YOUR_RAPIDAPI_KEY'
```

#### Python (Requests)
```python
import requests

url = "https://website-contact-and-social-media-extractor.p.rapidapi.com/extract"
querystring = {"url": "https://example.com"}
headers = {
    "x-rapidapi-host": "website-contact-and-social-media-extractor.p.rapidapi.com",
    "x-rapidapi-key": "YOUR_RAPIDAPI_KEY"
}

response = requests.get(url, headers=headers, params=querystring)
print(response.json())
```

#### Node.js (Axios)
```javascript
const axios = require('axios');

const options = {
  method: 'GET',
  url: 'https://website-contact-and-social-media-extractor.p.rapidapi.com/extract',
  params: {url: 'https://example.com'},
  headers: {
    'x-rapidapi-host': 'website-contact-and-social-media-extractor.p.rapidapi.com',
    'x-rapidapi-key': 'YOUR_RAPIDAPI_KEY'
  }
};

axios.request(options).then(function (response) {
  console.log(response.data);
}).catch(function (error) {
  console.error(error);
});
```

---

### 2. Zyla Labs Integration

#### cURL
```bash
curl --request GET \
  --url 'https://zylalabs.com/api/12977/website+contact+and+social+media+extractor+api/extract?url=https%3A%2F%2Fexample.com' \
  --header 'Authorization: Bearer YOUR_ZYLA_API_KEY'
```

#### Python (Requests)
```python
import requests

url = "https://zylalabs.com/api/12977/website+contact+and+social+media+extractor+api/extract"
querystring = {"url": "https://example.com"}
headers = {
    "Authorization": "Bearer YOUR_ZYLA_API_KEY"
}

response = requests.get(url, headers=headers, params=querystring)
print(response.json())
```

#### Node.js (Axios)
```javascript
const axios = require('axios');

const options = {
  method: 'GET',
  url: 'https://zylalabs.com/api/12977/website+contact+and+social+media+extractor+api/extract',
  params: {url: 'https://example.com'},
  headers: {
    'Authorization': 'Bearer YOUR_ZYLA_API_KEY'
  }
};

axios.request(options).then(function (response) {
  console.log(response.data);
}).catch(function (error) {
  console.error(error);
});
```

---

### 3. Direct API Integration (For Custom Enterprise Keys)

#### cURL
```bash
curl --request GET \
  --url 'https://api.ramzi-net.tk/extract?url=https%3A%2F%2Fexample.com' \
  --header 'X-API-Key: YOUR_CUSTOM_API_KEY'
```

#### Python (Requests)
```python
import requests

url = "https://api.ramzi-net.tk/extract"
querystring = {"url": "https://example.com"}
headers = {
    "X-API-Key": "YOUR_CUSTOM_API_KEY"
}

response = requests.get(url, headers=headers, params=querystring)
print(response.json())
```

#### Node.js (Axios)
```javascript
const axios = require('axios');

const options = {
  method: 'GET',
  url: 'https://api.ramzi-net.tk/extract',
  params: {url: 'https://example.com'},
  headers: {
    'X-API-Key': 'YOUR_CUSTOM_API_KEY'
  }
};

axios.request(options).then(function (response) {
  console.log(response.data);
}).catch(function (error) {
  console.error(error);
});
```

---

## 📄 Response JSON Schema

Below is an example of the structured response returned by the API:

```json
{
  "status": "success",
  "domain": "example.com",
  "emails": [
    "info@example.com",
    "support@example.com"
  ],
  "phones": [
    "+1-555-0199",
    "+1-555-0120"
  ],
  "socials": {
    "facebook": "https://facebook.com/example",
    "instagram": "https://instagram.com/example",
    "linkedin": "https://linkedin.com/company/example",
    "twitter": "https://twitter.com/example",
    "youtube": "https://youtube.com/c/example",
    "pinterest": null,
    "tiktok": null,
    "github": "https://github.com/example"
  },
  "execution_time_seconds": 1.24
}
```

---

## 🔒 Security & SSRF Policy

To protect both our infrastructure and private networks, this API blocks requests targeting internal local networks (e.g. `localhost`, `127.0.0.1`, `192.168.x.x`, etc.). If you query a private IP domain, the API will reject it with a `400 Bad Request` code:

```json
{
  "detail": "Invalid URL or target IP belongs to a private network."
}
```

---

## 📞 Support & Custom Plans

Need custom extraction limits or dedicated server instance? Feel free to contact us:
*   **Website:** [Ramzi-Net](https://ramzi-net.tk)
*   **Email:** Mr.ramzi1987@gmail.com
