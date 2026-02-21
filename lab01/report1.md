---
## Front matter
title: "Лабораторная работа №1"
subtitle: "Отчет"
author: "Мосолов Александр Денисович"

## Generic otions
lang: ru-RU
toc-title: "Содержание"

## Bibliography
bibliography: bib/cite.bib
csl: pandoc/csl/gost-r-7-0-5-2008-numeric.csl

## Pdf output format
toc: true # Table of contents
toc-depth: 2
lof: true # List of figures
lot: false # List of tables
fontsize: 12pt
linestretch: 1.5
papersize: a4
documentclass: scrreprt
## I18n polyglossia
polyglossia-lang:
  name: russian
  options:
	- spelling=modern
	- babelshorthands=true
polyglossia-otherlangs:
  name: english
## I18n babel
babel-lang: russian
babel-otherlangs: english
## Fonts
mainfont: PT Serif
romanfont: PT Serif
sansfont: PT Sans
monofont: PT Mono
mainfontoptions: Ligatures=TeX
romanfontoptions: Ligatures=TeX
sansfontoptions: Ligatures=TeX,Scale=MatchLowercase
monofontoptions: Scale=MatchLowercase,Scale=0.9
## Biblatex
biblatex: true
biblio-style: "gost-numeric"
biblatexoptions:
  - parentracker=true
  - backend=biber
  - hyperref=auto
  - language=auto
  - autolang=other*
  - citestyle=gost-numeric
## Pandoc-crossref LaTeX customization
figureTitle: "Рис."
tableTitle: "Таблица"
listingTitle: "Листинг"
lofTitle: "Список иллюстраций"
lotTitle: "Список таблиц"
lolTitle: "Листинги"
## Misc options
indent: true
header-includes:
  - \usepackage{indentfirst}
  - \usepackage{float} # keep figures where there are in the text
  - \floatplacement{figure}{H} # keep figures where there are in the text
---

# Цель работы

Подготовить рабочее пространство для выполнения лабораторных работ по математическому моделированию, настроить систему контроля версий Git, ознакомиться с рабочей средой языка Julia и создать базовую структуру проекта с использованием пакета DrWatson.

# Задание

1. Создать иерархию каталогов для рабочего пространства курса.
2. Склонировать шаблон репозитория для лабораторных работ.
3. Инициализировать курс и выполнить подготовительные скрипты.
4. Сформировать структуру файлов проекта на базе DrWatson.
5. Изучить структуру файлов, скриптов на Julia и шаблонов отчетов Quarto.

# Выполнение лабораторной работы

Для начала работы я открыл терминал PowerShell и создал базовую структуру каталогов для учебного курса по математическому моделированию. Для этого я использовал команду `mkdir` с ключом `-p`, чтобы создать сразу всю вложенную иерархию папок `~/work/study/2026-1/2026-1==study--mathmod` (рис.[-@fig:001]).

![Создание рабочей директории](image/1.png){#fig:001 width=70% height=70%}

Перейдя в созданную директорию, я выполнил клонирование шаблона рабочего пространства из удаленного репозитория. С помощью команды `git clone` были скачаны все необходимые файлы проекта с платформы gitverse.ru, при этом терминал отобразил успешное получение 546 объектов и разрешение дельт (рис.[-@fig:002]).

![Клонирование репозитория](image/2.png){#fig:002 width=70% height=70%}

Далее необходимо было инициализировать сам курс. Я создал файл конфигурации `COURSE`, записав в него аббревиатуру предмета `mathmod` с помощью команды `echo`. После этого я запустил подготовительный скрипт утилиты make командой `make prepare` (рис.[-@fig:003]).

![Инициализация курса и подготовка](image/3.png){#fig:003 width=70% height=70%}

Следующим шагом стала настройка проекта для языка Julia с использованием пакета DrWatson. Я открыл редактор кода и проанализировал скрипт `setup_project.jl`, который автоматизирует создание среды: скрипт инициализирует новую директорию `project`, переходит в неё и генерирует необходимые подпапки, такие как `data` и `plots`, для удобного хранения результатов вычислений и графиков (рис.[-@fig:004]).

![Скрипт создания структуры проекта на Julia](image/4.png){#fig:004 width=70% height=70%}

После успешного выполнения скриптов настройки, в навигаторе файлов редактора сформировалась полная структура проекта для первой лабораторной работы. Внутри каталога `labs/lab01/project` появились необходимые папки `data`, `markdown`, `notebooks`, `plots`, `scripts`, а также базовые исполняемые скрипты, включая файл модели экспоненциального роста `01_exponential_growth.jl` (рис.[-@fig:005]).

![Сформированная структура файлов проекта](image/5.png){#fig:005 width=70% height=70%}

Для оформления результатов работы используется формат Quarto. Я открыл и изучил файл отчета `report.qmd`, в котором реализована модульная структура: разделы документа, описывающие базовый эксперимент и параметрическое исследование, подгружаются динамически из соответствующих markdown-файлов с помощью специальных директив включения (рис.[-@fig:006]).

![Настройка модульного отчета в Quarto](image/6.png){#fig:006 width=70% height=70%}

Наконец, я ознакомился со вспомогательными скриптами проекта, в частности с `tangle.jl`. Этот файл на языке Julia отвечает за конвертацию и обработку кода с использованием пакетов `DrWatson` и `Literate`, а его основная функция `main()` настроена на прием аргументов командной строки для гибкого управления генерацией производных форматов отчетов (рис.[-@fig:007]).

![Код вспомогательного скрипта генерации отчетов](image/7.png){#fig:007 width=70% height=70%}

# Выводы

В ходе выполнения лабораторной работы я успешно подготовил рабочее пространство для изучения курса математического моделирования. Были освоены базовые навыки работы с терминалом, клонирования шаблонов репозиториев с использованием Git, а также развертывания структуры научно-исследовательских проектов на языке Julia с помощью пакета DrWatson и системы генерации отчетов Quarto.
