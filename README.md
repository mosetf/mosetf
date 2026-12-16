### Moses Abwova
Backend engineer. [Portfolio](https://abwova-portfolio.vercel.app) · Nairobi, Kenya

---

#### What I do

I build Django backends for real usage, not demos. The difference matters when your API handles traffic from people who have no idea what Django is and don't need to.

Most of my actual work lives in the things that are easy to skip: token rotation that actually invalidates, RBAC that doesn't become middleware spaghetti, and migrations you can run on a Thursday without holding your breath.

#### What I'm good at

Django past the tutorial stage. Custom user models, middleware chains, signals. The parts that tutorials gloss over because explaining them cleanly is hard.

Databases. I probably spend more time on schema design than is normal. Foreign key strategies, when to denormalize, whether to index now or wait. A good schema makes the application layer simpler. A bad one means every new feature starts with a migration argument.

Security beyond `@login_required`. JWT rotation with blacklisting. Role-based access that holds up past three or four roles. APIs where secure is the default.

#### Stack

![Python](https://img.shields.io/badge/Python-FF7F50?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-FF7F50?style=flat-square&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-FF7F50?style=flat-square&logo=postgresql&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-FF7F50?style=flat-square&logo=celery&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF7F50?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-FF7F50?style=flat-square&logo=docker&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-FF7F50?style=flat-square&logo=websocket&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-FF7F50?style=flat-square&logo=react&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-FF7F50?style=flat-square&logo=next.js&logoColor=white)

#### What I'm learning

I built CropAI to explore how weather and crop data could support harvest decisions for Kenyan smallholder farmers. I deployed the Django backend on Azure and built an XGBoost pipeline for yield estimation. I tested a fine-tuned Qwen model with FAISS retrieval separately in a local prototype.

Most of the yield models performed worse when I tested them on counties they hadn't seen. That's the part I'm still working through: when to show an estimate and when to fall back to simpler guidance.

#### Working with me

I argue about schemas before writing application code. Edge cases get tested because I've been burned. And I'd rather ship something simple that works than something clever that might not. The goal is code the next person can read without a walkthrough.

---

#### Get in touch

[stanlym315@gmail.com](mailto:stanlym315@gmail.com)
