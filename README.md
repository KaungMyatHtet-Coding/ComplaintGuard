# ComplaintGuard

ComplaintGuard is an academic prototype for routing financial complaints. Customers submit complaints and track replies and status. Staff work their department queue, and managers review low-confidence cases and can override a route with a recorded reason.

## Architecture and classification

The Next.js and TypeScript frontend uses Firebase Auth and Firestore emulators. A Python 3.12 FastAPI service authorizes complaint operations and runs inference. Firestore rules separately control document access. See the [architecture](docs/architecture.md) and [access matrix](docs/access_matrix.md).

The classifier on this branch uses scikit-learn TF-IDF and Multinomial Naive Bayes, trained on a sample of CFPB English complaint records. English scores below 0.60 and Myanmar or mixed-language complaints go to manual review. The confidence score is uncalibrated.

## Run locally

Use Node.js 22, npm, Python 3.12 and Java. From the repository root in PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt -r requirements-data.txt -r ml-api/requirements.txt
npm.cmd --prefix frontend ci
npm.cmd --prefix firebase ci
Copy-Item frontend/.env.example frontend/.env.local
```

Follow [local setup](docs/local_setup.md) for the emulator, API and frontend sequence. Obtain the reviewed V1 model from the project owner and verify its digest before loading it from `models/generated/cfpb_department_model_v1.joblib`. The model and raw complaint narratives are excluded from Git. A fresh emulator setup may need network access to download binaries.

Use fictional records and local emulator identities. Production Firebase and public deployment are outside the verified runtime.

[Official portfolio](https://kaungmyathtet.tech/)
