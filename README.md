I build backend services and tools for industrial automation. I’m open to senior backend, systems integration and engineering software roles.

Рассматриваю предложения по бэкенду, интеграции АСУ ТП и инженерному ПО. Мне интересны задачи, где нужно разобраться в устройстве формата и проверить, что при переносе ничего не потерялось.

[Share a public job posting · Предложить вакансию](https://github.com/OopsSec/OopsSec/issues/new?title=Job%20opportunity&body=Public%20job%20URL%20%2F%20%D0%A1%D1%81%D1%8B%D0%BB%D0%BA%D0%B0%20%D0%BD%D0%B0%20%D0%BE%D1%82%D0%BA%D1%80%D1%8B%D1%82%D1%83%D1%8E%20%D0%B2%D0%B0%D0%BA%D0%B0%D0%BD%D1%81%D0%B8%D1%8E%3A%20). Достаточно ссылки на вакансию. Обсуждение открытое.

### [splan2dxf](https://github.com/OopsSec/splan2dxf)

I built this converter so students could edit sPlan drawings in AutoCAD. The Windows app and the browser version share the same Go code. The browser runs it locally using WebAssembly, so drawings stay on the device.

<a href="https://oopssec.github.io/splan2dxf/ru/splan-v-excel/#sheets"><img src="https://raw.githubusercontent.com/OopsSec/splan2dxf/main/docs/overview.svg" width="810" alt="R1 on sheet 2 is highlighted in the circuit and the parts list. На листе 2 выделен R1 номиналом 470 Ом."></a>

[Open the three-sheet example](https://oopssec.github.io/splan2dxf/splan-to-excel/#sheets) · [Открыть перечень](https://oopssec.github.io/splan2dxf/ru/splan-v-excel/#sheets) · [Windows x64 ZIP](https://github.com/OopsSec/splan2dxf/releases/latest/download/SPlan8ToDXF_Win64.zip)

На каждом из трёх листов есть резистор R1. Выберите в перечне R1 со второго листа. На схеме выделится резистор 470 Ом.

### Engineering notes · Из практики

- **File handling** — [rolling back a failed export](https://github.com/OopsSec/splan2dxf/blob/v1.12.0/internal/converter/main.go#L190-L284) and [testing eight simultaneous saves](https://github.com/OopsSec/splan2dxf/blob/v1.12.0/internal/converter/io_compat_test.go#L230-L271).
- **CAD** — [a contributor’s AutoCAD check](https://github.com/OopsSec/splan2dxf/blob/main/docs/AUTOCAD.md#english) showed why moving a grouped component can leave a gap in a wire. [Two public drawings](https://github.com/OopsSec/splan2dxf/blob/main/verification/README.md#freecad) let you check the scale and text in FreeCAD.
- **WebAssembly** — [matching references to drawing labels](https://github.com/OopsSec/splan2dxf/blob/v1.12.0/internal/converter/web_wasm.go#L209-L229) and [checking R1 against R10 and R11](https://github.com/OopsSec/splan2dxf/blob/v1.12.0/verification/xlsx.py#L275-L326).

[Development plan · План разработки](https://github.com/OopsSec/splan2dxf/blob/main/docs/ROADMAP.md) · [Contribute · Как помочь](https://github.com/OopsSec/splan2dxf/blob/main/.github/CONTRIBUTING.md)
