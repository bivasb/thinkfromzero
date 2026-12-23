# Think From Zero

**Explore clear thinking in AI-assisted software development.**

For software engineers and AI practitioners.

## How it works

```mermaid
flowchart TD
    A[Landing page] --> B[Assessment]
    B --> C{Submit?}
    C -->|Local preview| D[Review locally]
    C -->|Configured endpoint| E[AWS Lambda]
    E --> F[DynamoDB]
```

> Static preview does not require a deployed backend.

A static website exploring clear thinking in an AI-assisted development workflow, with an assessment interface and an AWS Lambda submission handler.

## 🧭 Explore

| File | Purpose |
| --- | --- |
| `index.html` | Current landing page |
| `index-concept1.html`, `index-concept2.html`, `index-concept3.html` | Alternative page concepts |
| `assessment-start.html` | Assessment entry point |
| `styles.css`, `nav.js` | Shared presentation and navigation |
| `lambda_function.py` | Submission handler using DynamoDB |

## 🚀 Preview locally

```sh
git clone https://github.com/bivasb/thinkfromzero.git
cd thinkfromzero
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000>. The static preview needs no frontend build. Lambda is a separate backend.

## 🔒 Configuration

Configure your own Lambda endpoint and DynamoDB table; the handler reads `DYNAMODB_TABLE`. Use an IAM execution role with only the permissions it needs. Review the page's submission URL before testing a form so you do not send data to an existing deployment. Replace the committed `CNAME` when deploying your own copy. Keep credentials and submission data outside Git.

## License

Original code is provided under the [MIT license](LICENSE). Third-party components and media retain their own licenses and rights.

---

Explore more AI and engineering projects on [Bibhash Biswas's GitHub profile](https://github.com/bivasb).
