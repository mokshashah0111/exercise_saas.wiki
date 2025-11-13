## **Overview**

This is a minimal **Node.js/Express** server deployed on **Google App Engine (GAE)** Standard. It accepts a browser file upload (kept in memory), calls **Google Cloud Vision API** for **LABEL_DETECTION** and **TEXT_DETECTION**, and renders a results page.

## Folder Structure

```text
Exercise_SaaS/
├─ app.yaml
├─ index.js
├─ package.json
├─ package-lock.json
└─ views/
   ├─ layout.html
   ├─ index.html
   └─ result.html
```

## **Key Files**

### **app.yaml**  
```text 
runtime: nodejs20
```

### **package.json**  
```text
{
    "name": "saas-vision",
    "version": "1.0.0",
    "type": "module",
    "engines": { "node": ">=20" },
    "scripts": {
      "start": "node index.js"
    },
    "dependencies": {
      "@google-cloud/vision": "^4.3.0",
      "express": "^4.19.2",
      "multer": "^1.4.5-lts.1"
    }
  }
  
```

### **index.js**
```text
import express from "express";
import multer from "multer";
import {ImageAnnotatorClient} from "@google-cloud/vision";

const app = express();
const upload = multer({ storage: multer.memoryStorage() });
const vision = new ImageAnnotatorClient();

app.use(express.urlencoded({ extended: true }));
app.use(express.static("public"));

const page = (title, body) => `
<!doctype html><html><head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>${title}</title>
<style>
  body{font-family:system-ui,Arial,sans-serif;margin:2rem;max-width:900px}
  header{margin-bottom:1rem}
  .card{border:1px solid #e5e7eb;border-radius:12px;padding:1rem;margin:1rem 0}
  .grid{display:grid;gap:1rem}
  .btn{display:inline-block;padding:.6rem 1rem;border-radius:10px;border:1px solid #111}
  img{max-width:100%;height:auto;border-radius:10px}
  code,pre{background:#f8f9fa;padding:.2rem .4rem;border-radius:6px}
</style>
</head><body>
<header><h1>${title}</h1></header>
${body}
<footer><p>GAE • Google Cloud Vision API demo</p></footer>
</body></html>`;

app.get("/", (req, res) => {
  const body = `
  <div class="card">
    <p>Upload an image and I’ll run Google Cloud Vision (labels + OCR).</p>
    <form action="/analyze" method="post" enctype="multipart/form-data">
      <p><input type="file" name="image" accept="image/*" required></p>
      <button class="btn" type="submit">Analyze</button>
    </form>
  </div>`;
  res.send(page("SaaS Exercise: Cloud Vision", body));
});

app.post("/analyze", upload.single("image"), async (req, res) => {
  if (!req.file) return res.status(400).send("No file.");

  try {
    // Use in-memory buffer (GAE /tmp is ephemeral; buffer avoids disk)
    const [labelResult] = await vision.annotateImage({
      image: { content: req.file.buffer },
      features: [{ type: "LABEL_DETECTION", maxResults: 10 }]
    });

    const [textResult] = await vision.annotateImage({
      image: { content: req.file.buffer },
      features: [{ type: "TEXT_DETECTION" }]
    });

    const labels = (labelResult.labelAnnotations || []).map(l => ({
      description: l.description, score: (l.score || 0).toFixed(2)
    }));

    const ocr = textResult.fullTextAnnotation?.text || "(no text detected)";

    const body = `
      <div class="grid">
        <div class="card">
          <h2>Uploaded Image</h2>
          <img src="data:${req.file.mimetype};base64,${req.file.buffer.toString('base64')}" alt="upload preview">
        </div>
        <div class="card">
          <h2>Labels</h2>
          <ul>${labels.map(l => `<li>${l.description} — <code>${l.score}</code></li>`).join("")}</ul>
        </div>
        <div class="card">
          <h2>Extracted Text (OCR)</h2>
          <pre>${ocr.replace(/</g,"&lt;")}</pre>
        </div>
        <a class="btn" href="/">Analyze another image</a>
      </div>`;
    res.send(page("Results • Cloud Vision", body));
  } catch (e) {
    console.error(e);
    res.status(500).send(page("Error", `<div class="card"><pre>${e.message}</pre></div>`));
  }
});

const PORT = process.env.PORT || 8080;
app.listen(PORT, () => console.log(`Listening on ${PORT}`));  
```

## **How it works**
* `multer.memoryStorage()` keeps the uploaded file in RAM, no disk use.
* `ImageAnnotatorClient()` picks up Application Default Credentials on GAE.
* POST `/analyze` calls `annotateImage` twice; once for `labels` and once for `text`
* The uploaded image is displayed  inline.
* OCR text is HTML-escaped to avoid injection.

## **Deployment to GAE**  
### **1.) Select the project**
```text
gcloud config set project ex_saas  
```
### **2.) Attach Billing and enable APIs**
```text
gcloud beta billing projects link ex_saas --billing-account=moksha.shah@csueastbay.edu
gcloud services enable appengine.googleapis.com cloudbuild.googleapis.com vision.googleapis.com
```

### **3.) Create App Engine**
```text
gcloud app create --region=us-central
```

### **4.) Deploy**
```text
gcloud app deploy
gcloud app browse
```

### **5.) If deploy fails with staging bucket/permission**
```text
gcloud app repair
```

