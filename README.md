## Backend engineering · Industrial automation

Open to **senior backend, systems integration and engineering software** roles. I focus on reliable data exchange between industrial systems and on tools that catch errors before an export.

Рассматриваю предложения по **бэкенду, интеграции АСУ ТП и разработке инженерного ПО**. Интересны задачи от разбора форматов данных до автоматизации проверок.

[Share a public job posting · Предложить вакансию](https://github.com/aleksandrgapeev824/aleksandrgapeev824/issues/new?title=Job%20opportunity&body=Public%20job%20URL%20%2F%20%D0%A1%D1%81%D1%8B%D0%BB%D0%BA%D0%B0%20%D0%BD%D0%B0%20%D0%BE%D1%82%D0%BA%D1%80%D1%8B%D1%82%D1%83%D1%8E%20%D0%B2%D0%B0%D0%BA%D0%B0%D0%BD%D1%81%D0%B8%D1%8E%3A%20)

GitHub issues are public. Please share only a job link. Публикация открытая, достаточно ссылки без личных контактов.

### [splan2dxf](https://github.com/aleksandrgapeev824/splan2dxf) · Go, WebAssembly, JavaScript, Python

Open sPlan schematics, compare revisions and export editable DXF for AutoCAD. The same Go code runs on Windows and in the browser. Drawings stay on your device.

[**Try the viewer**](https://aleksandrgapeev824.github.io/splan2dxf/spl8-viewer/#demo) · [**Сравнить схемы**](https://aleksandrgapeev824.github.io/splan2dxf/ru/sravnit-shemy-splan/#compare) · [**Windows x64 ZIP**](https://github.com/aleksandrgapeev824/splan2dxf/releases/latest/download/SPlan8ToDXF_Win64.zip)

<a href="https://aleksandrgapeev824.github.io/splan2dxf/ru/splan-v-excel/#sheets"><img src="https://raw.githubusercontent.com/aleksandrgapeev824/splan2dxf/main/docs/overview.svg" width="810" alt="Three sPlan sheets with different values for R1. Листы 1, 2 и 3 — 330, 470 и 680 Ом."></a>

[Откройте перечень](https://aleksandrgapeev824.github.io/splan2dxf/ru/splan-v-excel/#sheets) и нажмите **R1 на втором листе**. На схеме подсветится обозначение резистора 470 Ом. Перечень можно выгрузить в Excel, а схему сохранить в DXF или PDF.

### Engineering examples · Инженерные решения

- **Go · File handling** — [Rollback after a failed export](https://github.com/aleksandrgapeev824/splan2dxf/blob/v1.12.0/internal/converter/main.go#L190-L284) and [a test with eight concurrent exports](https://github.com/aleksandrgapeev824/splan2dxf/blob/v1.12.0/internal/converter/io_compat_test.go#L230-L271).
- **WebAssembly · SVG** — [Mapping parts to drawing labels](https://github.com/aleksandrgapeev824/splan2dxf/blob/v1.12.0/internal/converter/web_wasm.go#L209-L229) and [testing R1 against R10 and R11](https://github.com/aleksandrgapeev824/splan2dxf/blob/v1.12.0/verification/xlsx.py#L275-L326).
- **Python · CAD** — [A community test in AutoCAD](https://github.com/aleksandrgapeev824/splan2dxf/blob/v1.12.0/docs/AUTOCAD.md#english) led to [repeatable DXF checks for scale, groups and editable text](https://github.com/aleksandrgapeev824/splan2dxf/blob/v1.12.0/verification/verify.py#L283-L327).

[Development plan · План разработки](https://github.com/aleksandrgapeev824/splan2dxf/blob/main/docs/ROADMAP.md) · [Contribute · Как помочь](https://github.com/aleksandrgapeev824/splan2dxf/blob/main/.github/CONTRIBUTING.md)
