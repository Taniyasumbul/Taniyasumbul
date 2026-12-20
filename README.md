<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="Taniya Sumbul — AI/ML and backend engineer"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/taniya-sumbul"><img src="https://img.shields.io/badge/linkedin-taniya--sumbul-a78bfa?style=flat-square&labelColor=161b22"/></a>
  <a href="mailto:sumbultaniya@gmail.com"><img src="https://img.shields.io/badge/email-sumbultaniya%40gmail.com-a78bfa?style=flat-square&labelColor=161b22"/></a>
  <a href="https://omnichan.studio"><img src="https://img.shields.io/badge/building-omnichan.studio-a78bfa?style=flat-square&labelColor=161b22"/></a>
</p>

<br/>

I'm an AI developer at **Lightning Leap Analytics** and a CS student at KIET (graduating 2027).

Most of my work is the part of AI products you don't see. I design the LangGraph workflows, write the APIs agents use to call tools and query Postgres, and set up RAG so their answers come from real data instead of guesses. At work, a handful of these workflows took about 40% of the manual effort off a few business processes.

Before agents, I started with classic ML and computer vision: training CNNs and YOLO models, fine-tuning transformers, and running inference on ESP32 boards. That work led to a patented waste-sorting system, and I still train custom models when a problem needs one rather than a prompt.

I also lead the Gen AI track at KIET's School of AI, ML & DS, where I teach LangChain, RAG and LLM basics to around 50 students.

<br/>

<p align="center">
  <img src="./assets/pipeline.svg" width="100%" alt="From raw data to a shipped agent: data, train, model, api, agent, ship"/>
</p>

## Backend

<p align="center">
  <img src="./assets/backend.svg" width="100%" alt="Requests through OmniChan's backend: each passes auth, tenant isolation, RBAC and the handler before reaching Postgres, LangGraph agents or the Ads APIs; one is denied at RBAC with a 403, and each writes a line to a live API log"/>
</p>

<table>
<tr><td width="20%"><b>APIs</b></td><td>20+ REST endpoints in Node.js and FastAPI · Google, Meta and LinkedIn Ads integrations · tool APIs that LangGraph agents call</td></tr>
<tr><td><b>Data</b></td><td>PostgreSQL schema design with Prisma · Neon serverless Postgres · MongoDB</td></tr>
<tr><td><b>Multi-tenant SaaS</b></td><td>Tenant isolation · role-based access control · encrypted credentials · full audit log</td></tr>
<tr><td><b>Agent infra</b></td><td>Human-approval gates before anything is published or spent · agent state persisted in Postgres</td></tr>
<tr><td><b>Shipping</b></td><td>Tests · Docker · CI/CD with GitHub Actions · Kubernetes · AWS</td></tr>
</table>

<br/>

## Things I've built

<table>
<tr>
<td width="50%" valign="top">

#### [OmniChan](https://omnichan.studio)
<sub>Next.js · TypeScript · Postgres · Prisma · LangGraph</sub>

A multi-tenant marketing platform with campaigns, social, paid ads, email, CRM and SEO in one workspace. I built the Google / Meta / LinkedIn Ads integration, which made campaign launches about 40% faster for 15+ marketers, and the agents that draft posts and campaigns. Nothing gets published or spent without a human approving it.

</td>
<td width="50%" valign="top">

#### [CoNexus](https://conexus-hdrd.onrender.com)
<sub>LangGraph · LangChain · RAG</sub>

Buyer and seller agents that negotiate with each other over several rounds, each following its own strategy. LangGraph keeps track of the deal state, and RAG brings back what was said in earlier rounds.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Onboarding Agents
<sub>Python · FastAPI · LangGraph · Neon Postgres</sub>

Takes a free-text onboarding plan and turns it into tasks. It flags anything `at_risk` or past its deadline and suggests next steps, using three agents run as a deterministic state machine. Everything is stored in Postgres so it can be audited.

</td>
<td width="50%" valign="top">

#### Smart Garbage System <sub>· patented</sub>
<sub>CNN · OpenCV · ESP32 · IoT</sub>

A waste classifier (92% accuracy across 6 classes) connected to IoT sensors, so bins can tell what's inside them and trigger collection.

</td>
</tr>
</table>

## Stack

<table>
<tr>
<td width="20%"><b>Gen AI & agents</b></td>
<td>
<img src="https://img.shields.io/badge/LangGraph-161b22?style=flat-square&logo=langchain&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/LangChain-161b22?style=flat-square&logo=langchain&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/RAG-161b22?style=flat-square&logo=databricks&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/LLM_evals-161b22?style=flat-square&logo=checkmarx&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/Hugging_Face-161b22?style=flat-square&logo=huggingface&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/FAISS_·_Chroma-161b22?style=flat-square&logo=meta&logoColor=a78bfa"/>
</td>
</tr>
<tr>
<td><b>ML & vision</b></td>
<td>
<img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,opencv&perline=4" height="32"/>
<br/>
<img src="https://img.shields.io/badge/Keras-161b22?style=flat-square&logo=keras&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/XGBoost-161b22?style=flat-square&logo=xgboost&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/Transformers-161b22?style=flat-square&logo=huggingface&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/Fine--tuning-161b22?style=flat-square&logo=pytorch&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/YOLOv5_/_v8-161b22?style=flat-square&logo=yolo&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/CNN_·_LSTM-161b22?style=flat-square&logo=tensorflow&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/Pandas_·_NumPy-161b22?style=flat-square&logo=pandas&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/ESP32_·_Arduino-161b22?style=flat-square&logo=espressif&logoColor=a78bfa"/>
</td>
</tr>
<tr>
<td><b>Backend & cloud</b></td>
<td>
<img src="https://skillicons.dev/icons?i=py,ts,js,java,cpp,nodejs,nextjs,react,fastapi,flask,postgres,prisma,mongodb,docker,kubernetes,aws,githubactions,linux&perline=18" height="32"/>
<br/>
<img src="https://img.shields.io/badge/REST_APIs-161b22?style=flat-square&logo=fastapi&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/SQL_·_schema_design-161b22?style=flat-square&logo=postgresql&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/Neon-161b22?style=flat-square&logo=postgresql&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/Multi--tenancy-161b22?style=flat-square&logo=cloudflare&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/RBAC-161b22?style=flat-square&logo=auth0&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/Audit_logging-161b22?style=flat-square&logo=databricks&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/Testing-161b22?style=flat-square&logo=pytest&logoColor=a78bfa"/>
<img src="https://img.shields.io/badge/CI/CD-161b22?style=flat-square&logo=githubactions&logoColor=a78bfa"/>
</td>
</tr>
</table>

<sub>AWS Certified AI Practitioner · Generative AI with LangChain · Machine Learning (MATLAB)</sub>

## Activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Taniyasumbul&show_icons=true&hide_border=true&bg_color=0d1117&title_color=a78bfa&icon_color=a78bfa&text_color=c9d1d9&hide_title=true&count_private=true" height="150"/>
  <img src="https://streak-stats.demolab.com?user=Taniyasumbul&hide_border=true&background=0d1117&ring=a78bfa&fire=a78bfa&currStreakLabel=c9d1d9&sideLabels=c9d1d9&dates=8b949e&sideNums=c9d1d9&currStreakNum=c9d1d9" height="150"/>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Taniyasumbul/Taniyasumbul/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Taniyasumbul/Taniyasumbul/output/github-snake.svg" />
    <img alt="contribution snake" src="https://raw.githubusercontent.com/Taniyasumbul/Taniyasumbul/output/github-snake-dark.svg" />
  </picture>
</p>

<p align="center"><sub>Open to AI / backend roles and collaborations. The fastest way to reach me is email.</sub></p>
