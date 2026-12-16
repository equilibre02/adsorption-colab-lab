# Лабораторная работа по физической химии: молекулярное моделирование пористости и адсорбции

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/equilibre02/adsorption-colab-lab/blob/main/lab_adsorption_student.ipynb)

Интерактивный вычислительный практикум в Google Colab по молекулярному моделированию пористой текстуры кристаллов и термодинамики адсорбции лёгких углеводородов (**C1–C5**) в пределе Генри методом пробных вставок Видома.

## Файлы для студентов

* **Рабочий ноутбук (Google Colab):** [`lab_adsorption_student.ipynb`](https://colab.research.google.com/github/equilibre02/adsorption-colab-lab/blob/main/lab_adsorption_student.ipynb)
* **Методические указания (Word):** [`lab_manual.docx`](https://github.com/equilibre02/adsorption-colab-lab/raw/main/lab_manual.docx)
* **Методические указания (PDF):** [`lab_manual.pdf`](https://github.com/equilibre02/adsorption-colab-lab/raw/main/lab_manual.pdf)
* **Лицензия:** [`LICENSE`](https://github.com/equilibre02/adsorption-colab-lab/blob/main/LICENSE)

## Объекты исследования

1. **ZIF-8** — цеолитоподобный имидазолатный каркас со сферическими полостями и узкими 6-членными окнами.
2. **UiO-66** — циркониевый металл-органический каркас с бимодальной системой октаэдрических и тетраэдрических полостей.
3. **Silicalite-1 (MFI)** — чистокремниевый гидрофобный цеолит с системой пересекающихся прямых и синусоидальных 10-членных каналов.

В качестве адсорбатов рассматривается гомологический ряд алканов **C1–C5**: метан (`C1`), этан (`C2`), пропан (`C3`), изобутан (`i-C4`), *н*-бутан (`n-C4`), изопентан (`i-C5`) и *н*-пентан (`n-C5`).

## Быстрый старт

1. Откройте методичку [`lab_manual.pdf`](https://github.com/equilibre02/adsorption-colab-lab/raw/main/lab_manual.pdf) или скачайте [`lab_manual.docx`](https://github.com/equilibre02/adsorption-colab-lab/raw/main/lab_manual.docx) — в ней приведены вся теория, формулы для кода и первичные справочные таблицы (раздел 3).
2. Нажмите кнопку **Open in Colab** выше и сохраните копию блокнота себе: **`Файл -> Сохранить копию на Диске`**.
3. Последовательно заполняйте параметры/формулы и запускайте блоки **1–10** сверху вниз, сверяясь с автоматическими самопроверками под каждым блоком (в завершении работы Блок 10 экспортирует сводную таблицу в `outputs/summary.csv` и строит графики Вант–Гоффа).
