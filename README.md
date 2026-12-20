[![GitHub](https://img.shields.io/github/stars/devsetgo?style=social)](https://github.com/devsetgo?tab=repositories)
# Hello / Dia dhuit

I build Python tooling—mostly around developer experience, validation, and workflow/modeling (BPMN). I’m also slowly trying to make time for Go and Vue.

If you find something useful here, feel free to fork it. PRs and issue reports are welcome.

## Featured Projects

### Pydantic Schema Forms

Schema-driven HTML forms from Pydantic/JSON Schema—aimed at turning validated models into usable UIs quickly.

- Repo: https://github.com/devsetgo/pydantic-schemaforms
- Docs: https://devsetgo.github.io/pydantic-schemaforms/stable/
- Live demo: https://pydantic-schemaforms.devsetgo.com/
- PyPI: https://pypi.org/project/pydantic-schemaforms/
- Python: 3.14+

[![PyPI](https://img.shields.io/pypi/v/pydantic-schemaforms)](https://pypi.org/project/pydantic-schemaforms/) [![Tests](https://github.com/devsetgo/pydantic-schemaforms/actions/workflows/testing.yml/badge.svg?branch=main)](https://github.com/devsetgo/pydantic-schemaforms/actions/workflows/testing.yml) [![Quality gate](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_pydantic-schemaforms&metric=alert_status)](https://sonarcloud.io/summary/overall?id=devsetgo_pydantic-schemaforms) [![Coverage](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_pydantic-schemaforms&metric=coverage)](https://sonarcloud.io/summary/overall?id=devsetgo_pydantic-schemaforms) [![Maintainability](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_pydantic-schemaforms&metric=sqale_rating)](https://sonarcloud.io/summary/overall?id=devsetgo_pydantic-schemaforms) [![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_pydantic-schemaforms&metric=vulnerabilities)](https://sonarcloud.io/summary/overall?id=devsetgo_pydantic-schemaforms)

### BumpCalVer

A CLI tool for calendar-based versioning (CalVer): bump versions consistently and keep releases moving without overthinking SemVer.

- Repo: https://github.com/devsetgo/bumpcalver
- Docs: https://devsetgo.github.io/bumpcalver/
- PyPI: https://pypi.org/project/bumpcalver/
- Python: 3.10+

[![PyPI](https://img.shields.io/pypi/v/bumpcalver)](https://pypi.org/project/bumpcalver/) [![Tests](https://github.com/devsetgo/bumpcalver/actions/workflows/testing.yml/badge.svg?branch=main)](https://github.com/devsetgo/bumpcalver/actions/workflows/testing.yml) [![Quality gate](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_bumpcalver&metric=alert_status)](https://sonarcloud.io/summary/overall?id=devsetgo_bumpcalver) [![Coverage](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_bumpcalver&metric=coverage)](https://sonarcloud.io/summary/overall?id=devsetgo_bumpcalver) [![Maintainability](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_bumpcalver&metric=sqale_rating)](https://sonarcloud.io/summary/overall?id=devsetgo_bumpcalver) [![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_bumpcalver&metric=vulnerabilities)](https://sonarcloud.io/summary/overall?id=devsetgo_bumpcalver)

### AI PR Assistant

A GitHub Action that autofills your pull request descriptions (and optionally titles and labels) using OpenAI or Claude—focused on explaining *why* a change is needed.

- Repo: https://github.com/devsetgo/ai-pr-assistant
- Docs: https://devsetgo.github.io/ai-pr-assistant/
- Marketplace: https://github.com/marketplace/actions/ai-pr-assistant
- Use: `uses: devsetgo/ai-pr-assistant@v26.12.06-003` (runs as a Docker action; no Python needed in your repo)

[![Release](https://img.shields.io/github/v/release/devsetgo/ai-pr-assistant)](https://github.com/devsetgo/ai-pr-assistant/releases/latest) [![Tests](https://github.com/devsetgo/ai-pr-assistant/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/devsetgo/ai-pr-assistant/actions/workflows/test.yml) [![Quality gate](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_ai-pr-assistant&metric=alert_status)](https://sonarcloud.io/summary/overall?id=devsetgo_ai-pr-assistant) [![Coverage](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_ai-pr-assistant&metric=coverage)](https://sonarcloud.io/summary/overall?id=devsetgo_ai-pr-assistant) [![Maintainability](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_ai-pr-assistant&metric=sqale_rating)](https://sonarcloud.io/summary/overall?id=devsetgo_ai-pr-assistant) [![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_ai-pr-assistant&metric=vulnerabilities)](https://sonarcloud.io/summary/overall?id=devsetgo_ai-pr-assistant)

### DevSetGo Lib (dsg_lib)

My personal “standard library” for Python projects: shared utilities and patterns I reuse across repos.

- Repo: https://github.com/devsetgo/devsetgo_lib
- Docs: https://devsetgo.github.io/devsetgo_lib/latest/
- PyPI: https://pypi.org/project/devsetgo-lib/
- Python: 3.10+

[![PyPI](https://img.shields.io/pypi/v/devsetgo-lib)](https://pypi.org/project/devsetgo-lib/) [![Tests](https://github.com/devsetgo/devsetgo_lib/actions/workflows/testing.yml/badge.svg?branch=main)](https://github.com/devsetgo/devsetgo_lib/actions/workflows/testing.yml) [![Quality gate](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_devsetgo_lib&metric=alert_status)](https://sonarcloud.io/summary/overall?id=devsetgo_devsetgo_lib) [![Coverage](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_devsetgo_lib&metric=coverage)](https://sonarcloud.io/summary/overall?id=devsetgo_devsetgo_lib) [![Maintainability](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_devsetgo_lib&metric=sqale_rating)](https://sonarcloud.io/summary/overall?id=devsetgo_devsetgo_lib) [![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_devsetgo_lib&metric=vulnerabilities)](https://sonarcloud.io/summary/overall?id=devsetgo_devsetgo_lib)

### DSG AI Tools

A Claude Code plugin: pre-PR review gates, focused code checks, backlog fixers (Sonar, failing Actions), commit and issue helpers, and fleet tools for working across many repos. Install it once and it's available in every project.

- Repo: https://github.com/devsetgo/dsg-ai-tools
- Install: `claude plugin install dsg-ai-tools --marketplace devsetgo/dsg-ai-tools`

[![Release](https://img.shields.io/github/v/release/devsetgo/dsg-ai-tools)](https://github.com/devsetgo/dsg-ai-tools/releases/latest) [![Skill lint](https://github.com/devsetgo/dsg-ai-tools/actions/workflows/skill-lint.yml/badge.svg?branch=main)](https://github.com/devsetgo/dsg-ai-tools/actions/workflows/skill-lint.yml)

## Metrics and Stats

<details>
<summary>Open</summary>

![devsetgo's GitHub Stats](https://github-readme-stats.vercel.app/api?username=devsetgo&theme=transparent&count_private=true&show_icons=true&rank_icon=github&locale=en)
![devsetgo's Most Used Languages](https://github-readme-stats.vercel.app/api/top-langs?username=devsetgo&theme=transparent&layout=donut&hide=css,php,ClassASP&langs_count=2&border_radius=10&show_icons=true&locale=en)
</details>
