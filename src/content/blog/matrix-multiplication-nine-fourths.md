---
title: "Показатель умножения матриц равен 9/4"
description: "Осенью 2026 года ИИ-модель OpenAI доказала, что ω = 9/4, и гипотеза ω = 2 оказалась неверной. Разбираю, откуда берётся 9/4 сверху (умножение многочленов), как устроена нижняя оценка и что из этого уже проверено."
date: 2026-12-10
tags: ["Algorithms", "Matrix Multiplication", "Complexity", "AI"]
readingTime: "15 min"
draft: false
---

<style>
.mm94-switcher { display: flex; flex-wrap: wrap; gap: .5rem; margin-bottom: 1.5rem; }
.mm94-switcher button { border: 1px solid var(--border); border-radius: 6px; padding: .4rem .9rem; background: var(--bg-secondary); color: var(--fg); cursor: pointer; font: inherit; font-size: .85rem; }
.mm94-switcher button[aria-pressed="true"] { background: var(--accent); color: white; border-color: var(--accent); }
.mm94-hidden { display: none !important; }
</style>

<div class="mm94-switcher not-prose" role="group" aria-label="Язык / Language">
<button type="button" data-mm94-language="ru" aria-pressed="true">Русский</button>
<button type="button" data-mm94-language="en" aria-pressed="false">English</button>
</div>

<div data-mm94-content="ru" lang="ru">

## Введение

Чуть больше года назад в посте [Matrix Multiplication with AlphaEvolve](/posts/matrix-multiplication) мы со студентами курса Algorithm Engineering разбирали, как Штрассен в 1969 году перемножил матрицы $2\times 2$ за 7 умножений вместо 8 и как AlphaEvolve в 2025 году нашла схему для $4\times 4$ с 48 умножениями вместо 49. Оба результата про конкретный маленький размер. Главный же теоретический вопрос всей области другой: как растёт стоимость умножения двух матриц $n\times n$ при $n \to \infty$?

Если две матрицы можно перемножить за $O(n^{s})$ арифметических операций, то нижняя грань (инфимум) таких $s$ называется **показателем умножения матриц** $\omega$. До осени 2026 года было известно $2 \le \omega < 2.3712$, и многие верили, что $\omega = 2$. То есть что умножать матрицы почти так же дёшево, как их складывать.

Осенью этот вопрос, похоже, закрыли. Рекорд до этого улучшали только в третьем знаке после запятой. Однако в конце сентября, 24 числа, OpenAI выложили препринт с оценкой $\omega < 2.258$, а 2 октября ещё один, [[An Upper Bound of 9/4 for the Matrix Multiplication Exponent]](https://github.com/openai/math/blob/main/preprints/Matrix-Multiplication-Nine-Fourths-October-2-2026/paper.pdf), с оценкой $\omega \le 9/4 = 2.25$. За восемь дней рекорд упал на $0.12$. А 24 ноября вышел третий препринт [[The matrix multiplication exponent is nine fourths]](https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf) с совпадающей нижней оценкой:

$$\omega = \frac{9}{4} \quad \text{над любым полем}.$$

Гипотеза $\omega = 2$ неверна: число операций растёт ровно на $1/4$ степени быстрее, чем размер ответа ($n^2$). Все три статьи написала внутренняя модель OpenAI, людей в авторах нет.

Ниже я попробую объяснить, откуда берётся $9/4$ сверху (там красивая и неожиданно короткая идея), как устроено доказательство снизу (там 111 страниц, поэтому только общая схема) и что из этого уже проверено независимо.

![История оценок на omega](/posts/matrix-multiplication-nine-fourths/omega-timeline.png)
*Верхние и нижние оценки на $\omega$, справа 2026 год по месяцам. Нижняя оценка $\omega \ge 2$ (надо хотя бы выписать $n^2$ чисел ответа) не менялась с 1969 года до 24 ноября 2026-го.*

## 0. От маленьких схем к показателю ω

Ответ состоит из $n^2$ чисел, и каждое надо хотя бы записать, поэтому $\omega \ge 2$. Классический алгоритм перемножения считает $n^2$ скалярных произведений длины $n$, поэтому $\omega \le 3$.

Связь с маленькими схемами из прошлого поста такая. Если матрицы $u\times u$ можно перемножить за $r$ умножений, не пользуясь коммутативностью, то схему можно применять рекурсивно к блокам. Получается алгоритм за $O(n^{\log_u r})$ операций, то есть $\omega \le \log_u r$:

| Схема | $u$ | $r$ | $\log_u r$ |
| --- | --- | --- | --- |
| Laderman, 1976 | 3 | 23 | 2.854 |
| [Strassen, 1969](https://en.wikipedia.org/wiki/Strassen_algorithm) | 2 | 7 | 2.807 |
| [AlphaEvolve, 2025](https://arxiv.org/abs/2506.13131) | 4 | 48 | 2.7925 |
| [AlphaTensor, 2022](https://www.nature.com/articles/s41586-022-05172-4), только над $\mathbb{F}_2$ | 4 | 47 | 2.777 |

Чтобы так получить $2.25$, нужна схема примерно с $u^{2.25}$ умножениями. Для $16 \times 16$ это 512 умножений, а четыре уровня Штрассена, например, дают $7^4 = 2401$. Таких маленьких схем никто не знает, и начиная с конца 1970-х все рекорды получены косвенно.

Идея косвенного пути такая. Возьмём какой-нибудь другой тензор $T$, который дёшево вычислять: его ранг (число умножений в лучшей билинейной схеме, см. [прошлый пост](/posts/matrix-multiplication#3-what-the-hell-are-these-tensor-decompositions)) равен $r$. Пусть из тензорной степени $T^{\otimes m}$ линейными заменами переменных и предельным переходом можно получить умножение матриц размера $N$. Тогда

$$\omega \le \frac{\log r^m}{\log N} = \frac{\log r}{\log N^{1/m}}.$$

Можно думать так: одна копия $T$ стоит $r$ умножений и даёт матричное умножение «размера» $N^{1/m}$. Нужен тензор, который дёшево стоит, но в котором спрятано много матричного умножения.

С 1990 года таким тензором был специально придуманный тензор Coppersmith–Winograd, а **лазерный метод** Штрассена вытаскивал из его высоких степеней много независимых матричных произведений. За 36 лет этот подход довели от $2.3755$ до [$2.371339$](https://arxiv.org/abs/2404.16349) и, после оптимизации с помощью AlphaEvolve, до [$2.371177$](https://arxiv.org/abs/2608.16884). Ещё в 2015 году [было доказано](https://arxiv.org/abs/1411.5414), что широкий класс вариантов лазерного метода на тензоре Coppersmith–Winograd не опустится ниже $2.3078$.

## 1. Верхняя оценка: умножение многочленов

В 2026 году в качестве $T$ взяли умножение многочленов.

### Разминка: Карацуба

Перемножим два многочлена первой степени:

$$({\color{green}x_0} + {\color{green}x_1}\xi)({\color{orange}y_0} + {\color{orange}y_1}\xi) = {\color{teal}z_0} + {\color{teal}z_1}\xi + {\color{teal}z_2}\xi^2,$$

$${\color{teal}z_0} = {\color{green}x_0}{\color{orange}y_0}, \quad {\color{teal}z_1} = {\color{green}x_0}{\color{orange}y_1} + {\color{green}x_1}{\color{orange}y_0}, \quad {\color{teal}z_2} = {\color{green}x_1}{\color{orange}y_1}.$$

Напрямую это 4 умножения, а [трюк Карацубы](https://en.wikipedia.org/wiki/Karatsuba_algorithm) обходится тремя:

$$
\begin{aligned}
m_1 &= {\color{green}x_0}\cdot{\color{orange}y_0} \\
m_2 &= {\color{green}x_1}\cdot{\color{orange}y_1} \\
m_3 &= ({\color{green}x_0}+{\color{green}x_1})\cdot({\color{orange}y_0}+{\color{orange}y_1})
\end{aligned}
\qquad
{\color{teal}z_0} = m_1, \quad {\color{teal}z_1} = m_3 - m_1 - m_2, \quad {\color{teal}z_2} = m_2.
$$

То же самое работает для любых длин. Многочлен с $a$ коэффициентами умножить на многочлен с $b$ коэффициентами можно за $a + b - 1$ умножений: вычислить оба многочлена в $a+b-1$ точках, перемножить значения и восстановить произведение интерполяцией. Интерполяция линейна, умножений в ней нет. Меньше нельзя: у ответа $a+b-1$ независимых коэффициентов. В виде тензора:

$$C(a, b) = \sum\limits_{i=0}^{a-1}\sum\limits_{j=0}^{b-1} {\color{green}x_i}\,{\color{orange}y_j}\,{\color{teal}z_{i+j}}, \qquad R\big(C(a,b)\big) = a + b - 1.$$

У $C(a,a)$ есть $a^2$ слагаемых, а ранг всего $2a - 1$. У матричного тензора $T_n = \sum_{i,j,k} x_{ij}\, y_{jk}\, z_{ki}$ слагаемых $n^3$, а ранг не меньше $n^2$. Умножение многочленов очень дешёвое, и вопрос только в том, сколько матричного умножения в нём спрятано.

### Где в многочленах матрицы

Самое простое: занулим в $C(a, b)$  все ${\color{green}x_i}$, кроме ${\color{green}x_0}$. Останется ${\color{green}x_0}\sum\limits_{j=0}^{b-1} {\color{orange}y_j}{\color{teal}z_j}$, то есть скалярное произведение длины $b$. В нём один общий индекс $j$: он есть у ${\color{orange}y}$ и ${\color{teal}z}$, а у ${\color{green}x}$ его нет. В умножении матриц $T_n = \sum x_{ij}\, y_{jk}\, z_{ki}$ таких индексов три, и у каждого не участвует один из множителей: $j$ общий у $x$ и $y$, $k$ у $y$ и $z$, $i$ у $z$ и $x$. Поэтому если взять три скалярных произведения длины $b$, у которых индекс отсутствует по очереди у $x$, у $y$ и у $z$, и перемножить их тензорно, индексы соберутся в пары:

$$\Big({\color{green}x}\sum\limits_k {\color{orange}y_k}{\color{teal}z_k}\Big) \otimes \Big({\color{orange}y}\sum\limits_i {\color{teal}z_i}{\color{green}x_i}\Big) \otimes \Big({\color{teal}z}\sum\limits_j {\color{green}x_j}{\color{orange}y_j}\Big) = \sum_{i,j,k} {\color{green}X_{ij}}\,{\color{orange}Y_{jk}}\,{\color{teal}Z_{ki}} = T_b.$$

Здесь ${\color{green}X_{ij}} = {\color{green}x} \otimes {\color{green}x_i} \otimes {\color{green}x_j}$, и так же для ${\color{orange}Y}$ и ${\color{teal}Z}$. Получилось в точности умножение матриц $b\times b$: каждое скалярное произведение принесло один из трёх индексов.

Поэтому многочлены удобно симметризовать: взять тензорное произведение $C(a,a)$ и двух его копий с циклически переставленными ролями $x, y, z$. Ранг такого тензора не больше $(2a-1)^3$. Обозначим через $F(a,a)$ размер матричного умножения, который асимптотически получается из одной его копии (точное определение у [Шпильки](https://eccc.weizmann.ac.il/report/2026/281/), через высокие тензорные степени). Тогда

$$\omega \le \frac{3 \log(2a-1)}{\log F(a,a)}.$$

Простое зануление выше даёт $F(a,a) \ge a$, и оценка получается бесполезной, $\omega \le 3$. Если $F(a,a) \approx a^{\gamma}$, то в пределе $\omega \le 3/\gamma$:

- $\gamma = 1$ даёт $\omega \le 3$,
- $\gamma = 4/3$ даёт $\omega \le 9/4$,
- $\gamma = 3/2$ дало бы $\omega = 2$.

Вся задача свелась к тому, как быстро растёт $F(a,a)$.

### Два неравенства

**Утроение.** Умножаем короткий многочлен $f$ (у него $a$ коэффициентов) на длинный $g$ (у него $3h + a - 1$ коэффициентов). Разрежем $g$ на три куска, и коэффициенты ответа тоже на три диапазона. Почти каждый член ${\color{green}x_i}{\color{orange}y_j}{\color{teal}z_{i+j}}$ попадает в «свой» блок, кроме нескольких на стыках. Умножим переменные ${\color{orange}y}$ среднего куска на $\varepsilon$, а переменные ${\color{teal}z}$ среднего диапазона на $\varepsilon^{-1}$. Внутри блоков ничего не меняется, а члены на стыках получают множитель $\varepsilon$ и исчезают при $\varepsilon \to 0$. Членов с множителем $\varepsilon^{-1}$ нет: если ${\color{orange}y_j}$ из левого куска, то и ${\color{teal}z_{i+j}}$ из левого диапазона, и так же справа. В пределе остаются три умножения многочленов с $a$ и $h$ коэффициентами, которые не пересекаются по ${\color{orange}y}$ и ${\color{teal}z}$:

![Три сектора](/posts/matrix-multiplication-nine-fourths/three-sectors.png)
*Вырождение $C(2,7)$ в три копии $C(2,2)$. В клетке $(y_j, z_k)$ стоит $x_i$, если $k = j + i$. Цветные блоки выживают, а у зачёркнутых членов вес $\varepsilon$, и они исчезают. Все три блока используют одни и те же $x_0, x_1$. Средний блок «перевёрнут»: в нём $y$ и $z$ поменялись ролями. По мотивам рисунка 1 из [статьи OpenAI](https://github.com/openai/math/blob/main/preprints/Matrix-Multiplication-Nine-Fourths-October-2-2026/paper.pdf).*

Отсюда $F(a, 3h + a - 1) \ge 3F(a,h)$: если удлинить второй многочлен примерно втрое, матричного умножения внутри станет хотя бы втрое больше.

**Вогнутость.** Второе вырождение хитрее. Два умножения с общим первым множителем, $(f, g_1, g_2) \mapsto (fg_1, fg_2)$, где у $g_1, g_2$ по $b$ коэффициентов, вырождаются в умножение $f$ на многочлен с $b+1$ коэффициентом и на многочлен с $b-1$ коэффициентом. Здесь работает определитель $uw - vs$ и точная последовательность из теории представлений (конструкция Клебша–Гордана). Получается

$$2F(a,b) \ge F(a, b+1) + F(a, b-1),$$

то есть приращения $F(a, b+1) - F(a, b)$ не растут по $b$.

**Общий множитель.** В обоих вырождениях блоки делят общий первый множитель $f$, так что прямой суммы независимых задач ещё нет. Главная техническая новинка статьи в том, как их разделить. Если взять $2M$ копий тензора, где $M$ — число блоков, то блоки можно сделать полностью независимыми, и в придачу получается ещё скалярное произведение длины $M$, которое тоже идёт в дело. Переменным ${\color{green}x}$ раздаются пробные номера блоков с помощью корней из единицы (то есть дискретного преобразования Фурье), а вес $(g - h)^2 \ge 0$ при $\varepsilon \to 0$ оставляет только члены, где пробный номер $g$ совпал с настоящим номером $h$.

### От неравенств к оценке

Посмотрим, как это работает при $a = 2$. Известно, что $F(2,1) = 2$. Утроение при $a = h = 2$ даёт $F(2,7) \ge 3F(2,2)$: пять приращений от $F(2,2)$ до $F(2,7)$ в сумме не меньше $2F(2,2)$. По вогнутости каждое из них не больше первого, $F(2,2) - F(2,1) = F(2,2) - 2$. Значит,

$$2F(2,2) \le 5\big(F(2,2) - 2\big) \quad\Longrightarrow\quad F(2,2) \ge \frac{10}{3} \quad\Longrightarrow\quad \omega \le \frac{3\log 3}{\log(10/3)} \approx 2.737.$$

Многочлены первой степени, те самые, на которых работает трюк Карацубы, уже дают оценку лучше и Штрассена ($2.807$), и AlphaEvolve ($2.7925$).

<details>
<summary>В общем случае те же два неравенства применяются шаг за шагом.</summary>
<div>

Сначала сделаем один шаг по второму аргументу. Утроение с $h = b$ даёт $F(a, 3b+a-1) \ge 3F(a,b)$. От $b$ до $3b+a-1$ ровно $2b+a-1$ шагов, и приращения на них в сумме не меньше $2F(a,b)$. По вогнутости самое большое из них первое, $F(a,b+1) - F(a,b)$, значит, оно не меньше среднего:

$$F(a, b+1) \ge F(a,b)\Big(1 + \frac{2}{2b+a-1}\Big).$$

Двойка в числителе — это две лишние копии из утроения, а в знаменателе стоит длина отрезка, на котором они набираются. На диагонали $b = a$, и длина отрезка около $3a$.

Теперь пройдём по диагонали от $F(a,a)$ до $F(a+1,a+1)$ в два шага. Сначала удлиняем второй многочлен: $b = a$, множитель $1 + \frac{2}{3a-1}$. Потом первый. Умножить $f$ на $g$ или $g$ на $f$ одно и то же, поэтому $F(a+1,a) = F(a,a+1)$, и второй шаг устроен так же, только короткая длина теперь $a+1$: множитель $1 + \frac{2}{3a}$. Сдвиг по диагонали меняет оба аргумента, поэтому множителей два, каждый примерно $1 + \frac{2}{3a}$, а вместе

$$\frac{F(a+1,a+1)}{F(a,a)} \ge \frac{3a+1}{3a-1}\cdot\frac{3a+2}{3a} \approx 1 + \frac{4}{3a}.$$

Начнём с $F(1,1) = 1$ и перемножим такие множители для $1, 2, \dots, a-1$. Дроби $\frac{3i+2}{3i-1}$ сокращаются телескопически и дают $\frac{3a-1}{2}$, а дроби $\frac{3i+1}{3i}$ остаются произведением. Получается формула ниже.

Откуда берётся $4/3$. Так растёт сама степенная функция: $\frac{(a+1)^c}{a^c} = \big(1 + \frac{1}{a}\big)^c \approx 1 + \frac{c}{a}$. Если величина на каждом шаге умножается на $1 + \frac{c}{a}$, она растёт как $a^c$. У нас $c = 4/3$: два шага по $2/3$. Строго это проверяется в две строки. Раскроем куб: $\big(1 + \frac{1}{3i}\big)^3 \ge 1 + \frac{1}{i}$, поэтому

$$\prod_{i=1}^{a-1}\Big(1+\frac{1}{3i}\Big)^3 \ge \prod_{i=1}^{a-1}\frac{i+1}{i} = a,$$

то есть само произведение не меньше $a^{1/3}$. Множитель $\frac{3a-1}{2}$ не меньше $a$, и вместе получается $a^{4/3}$.

</div>
</details>

Получается

$$F(a,a) \ge \Lambda_a = \frac{3a-1}{2}\prod_{i=1}^{a-1}\Big(1 + \frac{1}{3i}\Big) \ge a^{4/3},$$

то есть $\gamma = 4/3$ и в пределе $\omega \le 9/4$. При $a = 2$ это те же $10/3$, что и выше.

![Оценка в зависимости от длины многочленов](/posts/matrix-multiplication-nine-fourths/rate-curve.png)
*Оценка $3\log(2a-1)/\log\Lambda_a$ в зависимости от длины многочленов $a$. При $a = 156$ она обгоняет Coppersmith–Winograd 1990 года, при $a = 188$ рекорд 2024 года, при $a = 190$ рекорд августа 2026-го. Предел $9/4$ достигается только при $a \to \infty$.*

Многочлены с 190 коэффициентами обгоняют 36 лет развития лазерного метода. А в изложении Шпильки есть упражнение на три строки: из тех же неравенств $F(4c-1, 4c-1) \ge 6F(c,c)$, откуда $\omega \le 6/\log_2 6 \approx 2.321$. Это уже заметно ниже всего, что было известно до осени.

### Это алгоритм?

Исходное доказательство OpenAI неконструктивное. Оно работает с асимптотическим спектром Штрассена: это числовые функции на тензорах, которые складываются на прямых суммах, перемножаются на тензорных произведениях и не растут при линейных заменах. Асимптотический ранг тензора равен максимуму таких функций, и в статье показано, что на $T_n$ каждая из них не больше $n^{9/4}$.

Явные алгоритмы потом построили люди. [Rafael Pass](https://arxiv.org/abs/2610.28627) получил алгоритм в целочисленной арифметике через «упаковки многочленов». [Amir Shpilka](https://eccc.weizmann.ac.il/report/2026/281/) написал изложение для студентов без подготовки и тоже выписал явный алгоритм. Базовый размер матрицы для показателя $9/4 + \varepsilon$ у них порядка $2^{(1/\varepsilon)^{O(1)}}$, то есть это типичные галактические алгоритмы.

А [Amanov, van den Berg и Zuiddam](https://arxiv.org/abs/2610.30054) доказали, что из этих ингредиентов ниже $9/4$ не выжать: это барьер для метода, как у лазерного метода был барьер $2.3078$. Месяц спустя появилось утверждение, что ниже $9/4$ не опустится вообще никакой метод.

## 2. Нижняя оценка: почему не 2

Ноябрьская статья доказывает, что $\omega \ge 9/4$ над любым полем. Модель такая: формальные арифметические схемы, в которых гейты складывают, вычитают, умножают и делят, а ответ должен совпадать с произведением матриц как тождество рациональных функций.

### Схема доказательства

1. **Сведение к конечному полю.** Пусть над каким-то полем $\omega < 9/4$. Тогда при некотором фиксированном размере $s$ найдётся билинейная схема с $r < s^{9/4}$ умножениями. Её коэффициенты порождают конечно порождённое кольцо, и тождества схемы переживают переход к фактору по максимальному идеалу, а этот фактор оказывается конечным полем. Значит, достаточно доказать оценку над конечными полями.
2. **Тензорные сети.** Над конечным полем удобно говорить о тензорных сетях: в вершинах стоят маленькие таблицы, по проводам ходят биты, и мы суммируем по всем внутренним проводам. В такую сеть переписывается любая булева схема. Задача-свидетель: дан список из $2^w$ слов по $2w$ бит, ответ 1, если все слова разные. [Сортирующая сеть](https://en.wikipedia.org/wiki/Bitonic_sorter) решает её с размером $O(w^2)$ на входной бит.
3. **Два противоречащих друг другу утверждения.** Первое доказывается без всяких предположений: любая сеть, которая проверяет $t$ независимых списков сразу (провода между списками разрешены), тратит больше $w^{\sigma}$ на входной бит при некотором $\sigma > 0$. Второе выводится из предположения $\omega < 9/4$: тогда любую сеть можно «сжать», то есть $d$ её копий реализовать дешевле, чем $d$ раз по отдельности: на каждой копии экономится степень логарифма от размера, с небольшой доплатой за каждый внешний бит. Если применить такое сжатие к сортирующей сети фиксированное число раз, получится $O(w^{\eta})$ на входной бит при $\eta < \sigma$. Противоречие.

Короче говоря, если бы матрицы умножались быстрее, то проверять, что в списках нет повторов, получалось бы слишком дёшево, а это доказуемо невозможно. Почти все 111 страниц уходят на то, чтобы из $\omega < 9/4$ вывести сжатие сетей.

### Откуда число 9/4

Тут есть красивая геометрическая интуиция. Функции из асимптотического спектра задают «цены» тензоров. Провод, который передаёт общий индекс между двумя участками, стоит пропорционально числу бит, и цена за бит работает как расстояние между участками. В $T_n = \sum x_{ij}\, y_{jk}\, z_{ki}$ три множителя $A, B, C$ и три индекса $i, j, k$, каждый из которых общий у двух множителей: это треугольник из трёх проводов. Разложение ранга $r$ устроено иначе: все три множителя видят одну общую метку $\ell \in \{1, \ldots, r\}$ (номер слагаемого). Из монотонности цены получается

$$(\text{периметр треугольника}) \cdot \log n \;\le\; (\text{цена общей метки за бит}) \cdot \log r,$$

то есть отношение периметра к цене общей метки является нижней оценкой на $\omega$.

![Треугольник и тренога](/posts/matrix-multiplication-nine-fourths/tripod.png)
*Слева: в евклидовой геометрии метка, общая для трёх точек, стоит половину периметра их треугольника, и отношение даёт только тривиальное $\omega \ge 2$. Справа: критическая конфигурация из статьи, тренога с единичными плечами. Расстояния между концами (по треноге) равны 2, и если общая метка стоит $8/3$, отношение равно $9/4$. Это интуиция, а не доказательство: в статье показано, что при $\omega < 9/4$ такая тренога невозможна, и из этого строится сжатие сетей.*

### Следствия

- **Конкретные размеры.** Любой билинейной схеме для матриц $n\times n$ нужно не меньше $\lceil n^{9/4}\rceil$ умножений, а любой арифметической схеме не меньше $\lceil n^{9/4}/2\rceil$ умножений и делений, даже если сложения бесплатны. Раньше для общих арифметических схем ничего лучше $\Omega(n^2)$ известно не было.
- **Для маленьких $n$ это слабо.** При $n = 2, 3, 4$ получается $5$, $12$ и $23$. Но для $2\times 2$ точный ответ 7 известен с 1971 года, для $3\times 3$ есть оценка 19 (Bläser, 2003), а формула Блезера $\frac52 n^2 - 3n$ для $4 \times 4$ даёт 28. Новая оценка обгоняет эту формулу только начиная с $n = 34$. Так что вопросы из прошлого поста (оптимальны ли 48 умножений для $4\times 4$ и нужны ли 23 для $3\times 3$ над $\mathbb{C}$) остаются открытыми.
- **Граничный ранг** матричного тензора не меньше $n^{9/4}$, а асимптотический ранг равен ровно $n^{9/4}$. Гипотеза Штрассена о tight-тензорах предсказывала здесь $n^2$, то есть она тоже опровергнута.
- **Прямоугольные матрицы.** По заявленному в [формализации](https://github.com/openai/math/blob/main/lean/docs/379.md) результату умножение матрицы $n\times n^{\beta}$ на $n^{\beta}\times n$ стоит $n^{2+o(1)}$ ровно при $\beta \le 1/2$. Для всех прямоугольных форм там выписана явная формула показателя.
- **Соседние задачи.** В алгебраической модели обращение матрицы и определитель имеют тот же показатель, что и умножение (это классические сведения Штрассена, Bunch–Hopcroft и Baur–Strassen). Значит, и для них ответ $9/4$.

## 3. Что проверено, а что нет

**Верхняя оценка** меньше чем за месяц получила несколько независимых изложений от людей: [Pass](https://arxiv.org/abs/2610.28627) (конструктивное доказательство), [Lü](https://arxiv.org/abs/2610.18914) (ключевой шаг в любой характеристике), [Amanov, van den Berg, Zuiddam](https://arxiv.org/abs/2610.30054) (над любым полем и с барьером), [Shpilka](https://eccc.weizmann.ac.il/report/2026/281/) (явный алгоритм), [Doğan, Lysikov, Sakabe, Walter](https://arxiv.org/abs/2611.09716). Забавная деталь: Шпилька в разделе про ИИ пишет, что разбирался в оригинальной статье вместе с ChatGPT и Claude. Доказательство занимает 13 страниц, и я бы считал верхнюю оценку установленным фактом.

**Нижняя оценка** сложнее:

- Статья на 111 страниц опирается на две сопутствующие работы, опубликованные в тот же день. Независимого разбора от специалистов пока нет.
- OpenAI заявляет [формализацию в Lean](https://github.com/openai/math/blob/main/lean/docs/379.md): показатель $9/4$ над любым полем для схем без делений, плюс отдельно доказано, что деления показатель не меняют. Оценка $\lceil n^{9/4}/2\rceil$ для каждого конкретного $n$ не формализована. И Lean проверяет формальное утверждение, а совпадают ли определения в нём с тем, что мы имеем в виду, надо смотреть отдельно. Независимого перезапуска проверки я пока не видел.
- Сам репозиторий OpenAI называет свои рукописи «сырыми исследовательскими данными», а в октябре [отозвал](https://github.com/openai/math/blob/main/history.md) три статьи по алгебраической геометрии из-за ошибки в знаке.
- Результат противоречит первой версии [препринта Zhi-Wei Sun](https://arxiv.org/abs/2610.13971) с оценкой граничного ранга: при $n = 2^8$ там заявлена верхняя оценка $2^{17}$, а новая нижняя оценка равна $2^{18}$. Кто-то из них ошибается.

Я бы пока формулировал так: верхняя оценка $9/4$ доказана, а нижняя очень сильно подкреплена (для 111-страничного препринта формализация в Lean — это гораздо больше обычного), но в учебник я бы её записал после разбора специалистами.

## 4. Маленькие размеры тоже сдвинулись

Той же осенью продвинулись и задачи из таблицы прошлого поста, причём тоже во многом с ИИ-помощью:

- **$3 \times 3$ над $\mathbb{F}_2$.** Нижняя оценка за 2026 год поднялась с 20 до 23: Wang (20, потом 21), независимо Yang et al. (21), [Rudich и Rousseau](https://arxiv.org/abs/2610.01639) (22, в Lean) и наконец [Tomar](https://arxiv.org/abs/2610.11823) (23, тоже в Lean). Значит, схема Лейдермана с 23 умножениями оптимальна над $\mathbb{F}_2$ и среди всех схем с целыми коэффициентами, и рекурсивный целочисленный алгоритм на блоках $3\times 3$ не даст показатель ниже $\log_3 23 \approx 2.854$. Над $\mathbb{C}$ ответ по-прежнему где-то между 19 и 23.
- **$3\times 2$ на $2\times m$.** [Jason Yang с GPT-6](https://arxiv.org/abs/2609.14393) доказал нижние оценки, которые совпадают с верхними оценками Hopcroft–Kerr при $m \le 6$, так что ранги 15, 20, 25 и 30 теперь известны точно.
- **$4 \times 4$** по-прежнему открыт: 48 умножений над $\mathbb{C}$ (а с рациональными коэффициентами [в любой характеристике, кроме 2](https://arxiv.org/abs/2506.13242)) и 47 над $\mathbb{F}_2$.

## 5. Что это значит на практике

Для видеокарт почти ничего не меняется. cuBLAS считает свои $n^3$ на тензорных ядрах, алгоритмы с показателем около $9/4$ галактические, и единственный быстрый алгоритм, который иногда используют на практике, по-прежнему Штрассен. Так что [задание](/posts/matrix-multiplication#6-algorithm-engineering-task-for-students) из прошлого поста остаётся актуальным: на реальном железе скорость определяют память, кэши и параллелизм, а не число умножений.

Ещё важно, что нижняя оценка доказана в алгебраической модели. Про битовые алгоритмы, например в модели Word RAM, она ничего не утверждает.

Но теперь известна граница. Любое $O(n^{\omega})$ в оценках сложности (решение систем, определитель, транзитивное замыкание графа) теперь означает $O(n^{2.25 + \varepsilon})$. А если нижняя оценка верна, то программы, которые пытались доказать $\omega = 2$, упираются в стену. Например, гипотезы группового подхода Cohn–Umans, из которых следовало бы $\omega = 2$, оказываются неверными.

## 6. Мысли напоследок

В прошлом посте ИИ сэкономил одно умножение для $4\times 4$, то есть 2%. Через год ИИ-модель закрыла вопрос про показатель, который стоял 57 лет, и ответ оказался не тем, на который ставило большинство. Люди меньше чем за месяц разобрали верхнюю оценку, переписали её по-своему и сделали конструктивной. Она занимает 13 страниц, и её вполне можно рассказать на семинаре. Изложение Шпильки как раз написано для студентов без подготовки, очень советую. С нижней оценкой ещё предстоит разобраться человечеству.

## 7. Задачи для студентов

1. **Вычисление и интерполяция.** Реализуйте умножение многочленов за $a + b - 1$ умножений через вычисление в точках и интерполяцию. Сравните точность в `double` для узлов $0, 1, 2, \ldots$ и для корней из единицы при росте степени и объясните разницу. Сравните скорость с Карацубой и FFT.
2. **Вырождение руками.** Постройте тензор $C(2,7)$ как трёхмерный массив, примените веса с рисунка выше и проверьте, что при $\varepsilon \to 0$ остаются ровно три блока $C(2,2)$. Повторите для других $a$ и $h$.
3. **Оценки через LP.** Запишите неравенства утроения и вогнутости вместе с $F(1, b) = b$, $F(a,b) = F(b,a)$ и $F(a,b) \ge \max(a,b)$ как линейную программу на сетке $1 \le a, b \le N$ и найдите наименьшее возможное значение $F(a,a)$. Сравните с $\Lambda_a$. При каком наименьшем $a$ оценка на $\omega$ становится лучше $2.3712$?

</div>

<div data-mm94-content="en" lang="en" class="mm94-hidden">

## Introduction

A bit more than a year ago, in the post [Matrix Multiplication with AlphaEvolve](/posts/matrix-multiplication), my Algorithm Engineering students and I went through how Strassen multiplied $2\times 2$ matrices with 7 multiplications instead of 8 in 1969, and how AlphaEvolve found a $4\times 4$ scheme with 48 multiplications instead of 49 in 2025. Both results are about one specific small size. The main theoretical question of the whole field is different: how does the cost of multiplying two $n\times n$ matrices grow as $n \to \infty$?

If two matrices can be multiplied with $O(n^{s})$ arithmetic operations, the infimum of all such $s$ is called the **matrix multiplication exponent** $\omega$. Until autumn 2026 we knew that $2 \le \omega < 2.3712$, and many believed that $\omega = 2$, i.e. that multiplying matrices is almost as cheap as adding them.

This autumn the question seems to have been closed. Before that, the record had only been improved in the third decimal place. But on September 24, OpenAI posted a preprint with $\omega < 2.258$, and on October 2 another one, [[An Upper Bound of 9/4 for the Matrix Multiplication Exponent]](https://github.com/openai/math/blob/main/preprints/Matrix-Multiplication-Nine-Fourths-October-2-2026/paper.pdf), with $\omega \le 9/4 = 2.25$. In eight days the record dropped by $0.12$. And on November 24 a third preprint, [[The matrix multiplication exponent is nine fourths]](https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf), came out with a matching lower bound:

$$\omega = \frac{9}{4} \quad \text{over every field}.$$

The conjecture $\omega = 2$ is false: the number of operations grows exactly $1/4$ of a power faster than the size of the answer ($n^2$). All three papers were written by an internal OpenAI model, with no human authors.

Below I'll try to explain where the upper bound of $9/4$ comes from (a beautiful and surprisingly short idea), how the lower bound proof is organized (111 pages, so only the overall outline), and what has already been checked independently.

![History of bounds on omega](/posts/matrix-multiplication-nine-fourths/omega-timeline-en.png)
*Upper and lower bounds on $\omega$; the right panel shows 2026 by month. The lower bound $\omega \ge 2$ (you have to at least write down the $n^2$ numbers of the answer) did not change from 1969 until November 24, 2026.*

## 0. From Small Schemes to the Exponent ω

The answer consists of $n^2$ numbers, and each of them has to be at least written down, so $\omega \ge 2$. The schoolbook algorithm computes $n^2$ dot products of length $n$, so $\omega \le 3$.

Here is the connection to the small schemes from the previous post. If $u\times u$ matrices can be multiplied with $r$ multiplications without using commutativity, the scheme can be applied recursively to blocks. This gives an algorithm with $O(n^{\log_u r})$ operations, i.e. $\omega \le \log_u r$:

| Scheme | $u$ | $r$ | $\log_u r$ |
| --- | --- | --- | --- |
| Laderman, 1976 | 3 | 23 | 2.854 |
| [Strassen, 1969](https://en.wikipedia.org/wiki/Strassen_algorithm) | 2 | 7 | 2.807 |
| [AlphaEvolve, 2025](https://arxiv.org/abs/2506.13131) | 4 | 48 | 2.7925 |
| [AlphaTensor, 2022](https://www.nature.com/articles/s41586-022-05172-4), over $\mathbb{F}_2$ only | 4 | 47 | 2.777 |

To get $2.25$ this way, you need a scheme with about $u^{2.25}$ multiplications. For $16 \times 16$ that's 512 multiplications, while four levels of Strassen, for example, give $7^4 = 2401$. Nobody knows such small schemes, and since the late 1970s all records have been obtained indirectly.

The indirect route goes like this. Take some other tensor $T$ that is cheap to compute: its rank (the number of multiplications in the best bilinear scheme, see the [previous post](/posts/matrix-multiplication#3-what-the-hell-are-these-tensor-decompositions)) is $r$. Suppose that matrix multiplication of size $N$ can be obtained from the tensor power $T^{\otimes m}$ by linear substitutions of variables and a limit. Then

$$\omega \le \frac{\log r^m}{\log N} = \frac{\log r}{\log N^{1/m}}.$$

One way to think about it: one copy of $T$ costs $r$ multiplications and yields matrix multiplication of "size" $N^{1/m}$. We need a tensor that is cheap but hides a lot of matrix multiplication inside.

Since 1990 that tensor was the specially designed Coppersmith–Winograd tensor, and Strassen's **laser method** extracted many independent matrix products from its high powers. Over 36 years this approach was pushed from $2.3755$ to [$2.371339$](https://arxiv.org/abs/2404.16349) and, after optimization with AlphaEvolve, to [$2.371177$](https://arxiv.org/abs/2608.16884). Back in 2015 it [was proved](https://arxiv.org/abs/1411.5414) that a broad class of laser method variants on the Coppersmith–Winograd tensor cannot go below $2.3078$.

## 1. Upper Bound: Polynomial Multiplication

In 2026, polynomial multiplication was taken as $T$.

### Warm-up: Karatsuba

Let's multiply two polynomials of degree one:

$$({\color{green}x_0} + {\color{green}x_1}\xi)({\color{orange}y_0} + {\color{orange}y_1}\xi) = {\color{teal}z_0} + {\color{teal}z_1}\xi + {\color{teal}z_2}\xi^2,$$

$${\color{teal}z_0} = {\color{green}x_0}{\color{orange}y_0}, \quad {\color{teal}z_1} = {\color{green}x_0}{\color{orange}y_1} + {\color{green}x_1}{\color{orange}y_0}, \quad {\color{teal}z_2} = {\color{green}x_1}{\color{orange}y_1}.$$

Done directly, that's 4 multiplications, but [Karatsuba's trick](https://en.wikipedia.org/wiki/Karatsuba_algorithm) needs only three:

$$
\begin{aligned}
m_1 &= {\color{green}x_0}\cdot{\color{orange}y_0} \\
m_2 &= {\color{green}x_1}\cdot{\color{orange}y_1} \\
m_3 &= ({\color{green}x_0}+{\color{green}x_1})\cdot({\color{orange}y_0}+{\color{orange}y_1})
\end{aligned}
\qquad
{\color{teal}z_0} = m_1, \quad {\color{teal}z_1} = m_3 - m_1 - m_2, \quad {\color{teal}z_2} = m_2.
$$

The same works for any lengths. A polynomial with $a$ coefficients can be multiplied by a polynomial with $b$ coefficients using $a + b - 1$ multiplications: evaluate both polynomials at $a+b-1$ points, multiply the values, and recover the product by interpolation. Interpolation is linear, so it has no multiplications. You can't do it with fewer: the answer has $a+b-1$ independent coefficients. As a tensor:

$$C(a, b) = \sum\limits_{i=0}^{a-1}\sum\limits_{j=0}^{b-1} {\color{green}x_i}\,{\color{orange}y_j}\,{\color{teal}z_{i+j}}, \qquad R\big(C(a,b)\big) = a + b - 1.$$

$C(a,a)$ has $a^2$ terms but rank only $2a - 1$. The matrix tensor $T_n = \sum_{i,j,k} x_{ij}\, y_{jk}\, z_{ki}$ has $n^3$ terms and rank at least $n^2$. Polynomial multiplication is very cheap, and the only question is how much matrix multiplication is hidden inside it.

### Where the Matrices Hide in Polynomials

The simplest thing: set all ${\color{green}x_i}$ in $C(a, b)$ to zero except ${\color{green}x_0}$. What remains is ${\color{green}x_0}\sum\limits_{j=0}^{b-1} {\color{orange}y_j}{\color{teal}z_j}$, a dot product of length $b$. It has one shared index $j$: ${\color{orange}y}$ and ${\color{teal}z}$ have it, and ${\color{green}x}$ doesn't. Matrix multiplication $T_n = \sum x_{ij}\, y_{jk}\, z_{ki}$ has three such indices, and each of them misses one of the factors: $j$ is shared by $x$ and $y$, $k$ by $y$ and $z$, $i$ by $z$ and $x$. So if we take three dot products of length $b$ whose index is missing from $x$, $y$ and $z$ in turn, and take their tensor product, the indices pair up:

$$\Big({\color{green}x}\sum\limits_k {\color{orange}y_k}{\color{teal}z_k}\Big) \otimes \Big({\color{orange}y}\sum\limits_i {\color{teal}z_i}{\color{green}x_i}\Big) \otimes \Big({\color{teal}z}\sum\limits_j {\color{green}x_j}{\color{orange}y_j}\Big) = \sum_{i,j,k} {\color{green}X_{ij}}\,{\color{orange}Y_{jk}}\,{\color{teal}Z_{ki}} = T_b.$$

Here ${\color{green}X_{ij}} = {\color{green}x} \otimes {\color{green}x_i} \otimes {\color{green}x_j}$, and similarly for ${\color{orange}Y}$ and ${\color{teal}Z}$. This is exactly $b\times b$ matrix multiplication: each dot product contributed one of the three indices.

That's why it is convenient to symmetrize polynomials: take the tensor product of $C(a,a)$ and two copies of it with cyclically permuted roles of $x, y, z$. The rank of this tensor is at most $(2a-1)^3$. Denote by $F(a,a)$ the size of matrix multiplication that one copy of it yields asymptotically (the precise definition, via high tensor powers, is in [Shpilka's notes](https://eccc.weizmann.ac.il/report/2026/281/)). Then

$$\omega \le \frac{3 \log(2a-1)}{\log F(a,a)}.$$

The simple zeroing above gives $F(a,a) \ge a$, and the bound is useless, $\omega \le 3$. If $F(a,a) \approx a^{\gamma}$, then in the limit $\omega \le 3/\gamma$:

- $\gamma = 1$ gives $\omega \le 3$,
- $\gamma = 4/3$ gives $\omega \le 9/4$,
- $\gamma = 3/2$ would give $\omega = 2$.

The whole problem comes down to how fast $F(a,a)$ grows.

### Two Inequalities

**Tripling.** We multiply a short polynomial $f$ (with $a$ coefficients) by a long polynomial $g$ (with $3h + a - 1$ coefficients). Cut $g$ into three pieces, and the coefficients of the answer into three ranges as well. Almost every term ${\color{green}x_i}{\color{orange}y_j}{\color{teal}z_{i+j}}$ falls into "its own" block, except a few at the seams. Multiply the ${\color{orange}y}$ variables of the middle piece by $\varepsilon$ and the ${\color{teal}z}$ variables of the middle range by $\varepsilon^{-1}$. Nothing changes inside the blocks, while the terms at the seams get a factor of $\varepsilon$ and vanish as $\varepsilon \to 0$. There are no terms with a factor of $\varepsilon^{-1}$: if ${\color{orange}y_j}$ is from the left piece, then ${\color{teal}z_{i+j}}$ is from the left range, and likewise on the right. In the limit we are left with three multiplications of polynomials with $a$ and $h$ coefficients that don't overlap in ${\color{orange}y}$ and ${\color{teal}z}$:

![Three sectors](/posts/matrix-multiplication-nine-fourths/three-sectors-en.png)
*Degeneration of $C(2,7)$ into three copies of $C(2,2)$. Cell $(y_j, z_k)$ contains $x_i$ if $k = j + i$. The colored blocks survive, while the crossed-out terms have weight $\varepsilon$ and vanish. All three blocks use the same $x_0, x_1$. The middle block is "flipped": $y$ and $z$ swap roles in it. Based on Figure 1 of the [OpenAI paper](https://github.com/openai/math/blob/main/preprints/Matrix-Multiplication-Nine-Fourths-October-2-2026/paper.pdf).*

Hence $F(a, 3h + a - 1) \ge 3F(a,h)$: if you make the second polynomial about three times longer, there is at least three times more matrix multiplication inside.

**Concavity.** The second degeneration is trickier. Two multiplications with a shared first factor, $(f, g_1, g_2) \mapsto (fg_1, fg_2)$, where $g_1, g_2$ have $b$ coefficients each, degenerate into multiplying $f$ by a polynomial with $b+1$ coefficients and by a polynomial with $b-1$ coefficients. This is where the determinant $uw - vs$ and an exact sequence from representation theory (the Clebsch–Gordan construction) come in. We get

$$2F(a,b) \ge F(a, b+1) + F(a, b-1),$$

that is, the increments $F(a, b+1) - F(a, b)$ do not increase in $b$.

**The shared factor.** In both degenerations the blocks share the common first factor $f$, so we don't have a direct sum of independent problems yet. The main technical novelty of the paper is how to separate them. If you take $2M$ copies of the tensor, where $M$ is the number of blocks, the blocks can be made fully independent, and as a bonus you also get a dot product of length $M$, which is put to use too. The ${\color{green}x}$ variables are assigned trial block numbers using roots of unity (that is, the discrete Fourier transform), and the weight $(g - h)^2 \ge 0$ as $\varepsilon \to 0$ keeps only the terms where the trial number $g$ matches the actual number $h$.

### From Inequalities to the Bound

Let's see how this works for $a = 2$. We know that $F(2,1) = 2$. Tripling with $a = h = 2$ gives $F(2,7) \ge 3F(2,2)$: the five increments from $F(2,2)$ to $F(2,7)$ add up to at least $2F(2,2)$. By concavity, each of them is at most the first one, $F(2,2) - F(2,1) = F(2,2) - 2$. Hence

$$2F(2,2) \le 5\big(F(2,2) - 2\big) \quad\Longrightarrow\quad F(2,2) \ge \frac{10}{3} \quad\Longrightarrow\quad \omega \le \frac{3\log 3}{\log(10/3)} \approx 2.737.$$

Degree-one polynomials, the very ones Karatsuba's trick works on, already give a bound better than both Strassen ($2.807$) and AlphaEvolve ($2.7925$).

<details>
<summary>In general, the same two inequalities are applied step by step.</summary>
<div>

First, let's take one step in the second argument. Tripling with $h = b$ gives $F(a, 3b+a-1) \ge 3F(a,b)$. From $b$ to $3b+a-1$ there are exactly $2b+a-1$ steps, and the increments over them add up to at least $2F(a,b)$. By concavity the largest of them is the first one, $F(a,b+1) - F(a,b)$, so it is at least the average:

$$F(a, b+1) \ge F(a,b)\Big(1 + \frac{2}{2b+a-1}\Big).$$

The 2 in the numerator is the two extra copies from tripling, and the denominator is the length of the stretch over which they are gained. On the diagonal $b = a$, and the stretch has length about $3a$.

Now let's walk along the diagonal from $F(a,a)$ to $F(a+1,a+1)$ in two steps. First we lengthen the second polynomial: $b = a$, factor $1 + \frac{2}{3a-1}$. Then the first one. Multiplying $f$ by $g$ is the same as multiplying $g$ by $f$, so $F(a+1,a) = F(a,a+1)$, and the second step works the same way, except that the short length is now $a+1$: factor $1 + \frac{2}{3a}$. A diagonal step changes both arguments, so there are two factors, each about $1 + \frac{2}{3a}$, and together

$$\frac{F(a+1,a+1)}{F(a,a)} \ge \frac{3a+1}{3a-1}\cdot\frac{3a+2}{3a} \approx 1 + \frac{4}{3a}.$$

Start with $F(1,1) = 1$ and multiply such factors for $1, 2, \dots, a-1$. The fractions $\frac{3i+2}{3i-1}$ telescope to $\frac{3a-1}{2}$, and the fractions $\frac{3i+1}{3i}$ remain as a product. This gives the formula below.

Where does $4/3$ come from? That's how the power function itself grows: $\frac{(a+1)^c}{a^c} = \big(1 + \frac{1}{a}\big)^c \approx 1 + \frac{c}{a}$. If a quantity is multiplied by $1 + \frac{c}{a}$ at every step, it grows like $a^c$. Here $c = 4/3$: two steps of $2/3$ each. Rigorously, this takes two lines. Expand the cube: $\big(1 + \frac{1}{3i}\big)^3 \ge 1 + \frac{1}{i}$, so

$$\prod_{i=1}^{a-1}\Big(1+\frac{1}{3i}\Big)^3 \ge \prod_{i=1}^{a-1}\frac{i+1}{i} = a,$$

that is, the product itself is at least $a^{1/3}$. The factor $\frac{3a-1}{2}$ is at least $a$, and together we get $a^{4/3}$.

</div>
</details>

The result is

$$F(a,a) \ge \Lambda_a = \frac{3a-1}{2}\prod_{i=1}^{a-1}\Big(1 + \frac{1}{3i}\Big) \ge a^{4/3},$$

that is, $\gamma = 4/3$ and in the limit $\omega \le 9/4$. For $a = 2$ this gives the same $10/3$ as above.

![Bound as a function of polynomial length](/posts/matrix-multiplication-nine-fourths/rate-curve-en.png)
*The bound $3\log(2a-1)/\log\Lambda_a$ as a function of the polynomial length $a$. At $a = 156$ it beats Coppersmith–Winograd from 1990, at $a = 188$ the 2024 record, and at $a = 190$ the August 2026 record. The limit $9/4$ is reached only as $a \to \infty$.*

Polynomials with 190 coefficients beat 36 years of laser method development. And Shpilka's notes contain a three-line exercise: the same inequalities give $F(4c-1, 4c-1) \ge 6F(c,c)$, hence $\omega \le 6/\log_2 6 \approx 2.321$. That is already well below everything known before the autumn.

### Is It an Algorithm?

The original OpenAI proof is non-constructive. It works with Strassen's asymptotic spectrum: real-valued functions on tensors that add up on direct sums, multiply on tensor products, and don't increase under linear substitutions. The asymptotic rank of a tensor equals the maximum of these functions, and the paper shows that on $T_n$ each of them is at most $n^{9/4}$.

Explicit algorithms were built later by people. [Rafael Pass](https://arxiv.org/abs/2610.28627) obtained an algorithm in integer arithmetic via "polynomial packings". [Amir Shpilka](https://eccc.weizmann.ac.il/report/2026/281/) wrote an exposition for students with no background and also wrote down an explicit algorithm. The base matrix size for exponent $9/4 + \varepsilon$ in these works is of order $2^{(1/\varepsilon)^{O(1)}}$, so these are typical galactic algorithms.

And [Amanov, van den Berg and Zuiddam](https://arxiv.org/abs/2610.30054) proved that these ingredients can't give anything below $9/4$: it's a barrier for the method, like the $2.3078$ barrier for the laser method. A month later came the claim that no method at all can go below $9/4$.

## 2. Lower Bound: Why Not 2

The November paper proves that $\omega \ge 9/4$ over every field. The model is formal arithmetic circuits whose gates add, subtract, multiply and divide, and the output must equal the matrix product as an identity of rational functions.

### Proof Outline

1. **Reduction to a finite field.** Suppose that $\omega < 9/4$ over some field. Then for some fixed size $s$ there is a bilinear scheme with $r < s^{9/4}$ multiplications. Its coefficients generate a finitely generated ring, and the identities of the scheme survive passing to the quotient by a maximal ideal, and this quotient turns out to be a finite field. So it suffices to prove the bound over finite fields.
2. **Tensor networks.** Over a finite field it is convenient to talk about tensor networks: small tables sit at the vertices, bits travel along the wires, and we sum over all internal wires. Any Boolean circuit can be rewritten as such a network. The witness problem: given a list of $2^w$ words of $2w$ bits each, output 1 if all words are distinct. A [sorting network](https://en.wikipedia.org/wiki/Bitonic_sorter) solves it with size $O(w^2)$ per input bit.
3. **Two contradicting statements.** The first one is proved with no assumptions: any network that checks $t$ independent lists at once (wires between the lists are allowed) spends more than $w^{\sigma}$ per input bit for some $\sigma > 0$. The second one follows from the assumption $\omega < 9/4$: then any network can be "compressed", i.e. $d$ copies of it can be implemented more cheaply than $d$ separate ones: each copy saves a power of the logarithm of the size, with a small surcharge for each external bit. Applying this compression to the sorting network a fixed number of times gives $O(w^{\eta})$ per input bit with $\eta < \sigma$. Contradiction.

In short, if matrices could be multiplied faster, checking lists for duplicates would become too cheap, and that is provably impossible. Almost all of the 111 pages go into deriving network compression from $\omega < 9/4$.

### Where 9/4 Comes From

There is a nice geometric intuition here. Functions from the asymptotic spectrum assign "prices" to tensors. A wire carrying a shared index between two parts costs in proportion to its number of bits, and the price per bit acts as a distance between the parts. In $T_n = \sum x_{ij}\, y_{jk}\, z_{ki}$ there are three factors $A, B, C$ and three indices $i, j, k$, each shared by two factors: a triangle of three wires. A rank-$r$ decomposition is organized differently: all three factors see one common label $\ell \in \{1, \ldots, r\}$ (the index of the term). Monotonicity of the price gives

$$(\text{triangle perimeter}) \cdot \log n \;\le\; (\text{price of the shared label per bit}) \cdot \log r,$$

so the ratio of the perimeter to the price of the shared label is a lower bound on $\omega$.

![Triangle and tripod](/posts/matrix-multiplication-nine-fourths/tripod-en.png)
*Left: in Euclidean geometry, a label shared by three points costs half the perimeter of their triangle, and the ratio gives only the trivial $\omega \ge 2$. Right: the critical configuration from the paper, a tripod with unit arms. The distances between the endpoints (along the tripod) are 2, and if the shared label costs $8/3$, the ratio is $9/4$. This is intuition, not a proof: the paper shows that such a tripod is impossible when $\omega < 9/4$, and builds network compression from that.*

### Consequences

- **Concrete sizes.** Any bilinear scheme for $n\times n$ matrices needs at least $\lceil n^{9/4}\rceil$ multiplications, and any arithmetic circuit needs at least $\lceil n^{9/4}/2\rceil$ multiplications and divisions, even if additions are free. Previously nothing better than $\Omega(n^2)$ was known for general arithmetic circuits.
- **For small $n$ this is weak.** For $n = 2, 3, 4$ it gives $5$, $12$ and $23$. But for $2\times 2$ the exact answer 7 has been known since 1971, for $3\times 3$ there is a bound of 19 (Bläser, 2003), and Bläser's formula $\frac52 n^2 - 3n$ gives 28 for $4 \times 4$. The new bound beats this formula only from $n = 34$ on. So the questions from the previous post (whether 48 multiplications are optimal for $4\times 4$, and whether 23 are needed for $3\times 3$ over $\mathbb{C}$) remain open.
- **The border rank** of the matrix tensor is at least $n^{9/4}$, and the asymptotic rank is exactly $n^{9/4}$. Strassen's conjecture on tight tensors predicted $n^2$ here, so it is refuted too.
- **Rectangular matrices.** According to the result claimed in the [formalization](https://github.com/openai/math/blob/main/lean/docs/379.md), multiplying an $n\times n^{\beta}$ matrix by an $n^{\beta}\times n$ matrix costs $n^{2+o(1)}$ exactly when $\beta \le 1/2$. It also gives an explicit formula for the exponent of every rectangular shape.
- **Related problems.** In the algebraic model, matrix inversion and the determinant have the same exponent as multiplication (these are the classical reductions by Strassen, Bunch–Hopcroft and Baur–Strassen). So the answer for them is $9/4$ as well.

## 3. What Has Been Checked and What Hasn't

**The upper bound** got several independent expositions by people in less than a month: [Pass](https://arxiv.org/abs/2610.28627) (a constructive proof), [Lü](https://arxiv.org/abs/2610.18914) (the key step in any characteristic), [Amanov, van den Berg, Zuiddam](https://arxiv.org/abs/2610.30054) (over every field and with a barrier), [Shpilka](https://eccc.weizmann.ac.il/report/2026/281/) (an explicit algorithm), [Doğan, Lysikov, Sakabe, Walter](https://arxiv.org/abs/2611.09716). A fun detail: the AI section of Shpilka's notes says that the original paper was worked through together with ChatGPT and Claude. The proof is 13 pages long, and I would consider the upper bound an established fact.

**The lower bound** is harder:

- The 111-page paper relies on two companion papers posted the same day. There is no independent review by experts yet.
- OpenAI claims a [Lean formalization](https://github.com/openai/math/blob/main/lean/docs/379.md): the exponent $9/4$ over every field for division-free circuits, plus a separate proof that divisions don't change the exponent. The bound $\lceil n^{9/4}/2\rceil$ for each concrete $n$ is not formalized. Also, Lean checks the formal statement, and whether its definitions match what we actually mean has to be checked separately. I haven't seen an independent rerun of the check yet.
- The OpenAI repository itself calls its manuscripts "raw research data", and in October it [withdrew](https://github.com/openai/math/blob/main/history.md) three algebraic geometry papers because of a sign error.
- The result contradicts the first version of [Zhi-Wei Sun's preprint](https://arxiv.org/abs/2610.13971) with a border rank bound: for $n = 2^8$ it claims an upper bound of $2^{17}$, while the new lower bound is $2^{18}$. One of them is wrong.

For now I would put it this way: the upper bound of $9/4$ is proven, and the lower bound is very strongly supported (for a 111-page preprint, a Lean formalization is far more than usual), but I would put it into a textbook only after experts have gone through it.

## 4. Small Sizes Moved Too

The same autumn, problems from the table in the previous post moved forward too, and also largely with AI help:

- **$3 \times 3$ over $\mathbb{F}_2$.** The lower bound rose from 20 to 23 during 2026: Wang (20, then 21), independently Yang et al. (21), [Rudich and Rousseau](https://arxiv.org/abs/2610.01639) (22, in Lean), and finally [Tomar](https://arxiv.org/abs/2610.11823) (23, also in Lean). So Laderman's scheme with 23 multiplications is optimal over $\mathbb{F}_2$ and among all schemes with integer coefficients, and a recursive integer algorithm on $3\times 3$ blocks won't give an exponent below $\log_3 23 \approx 2.854$. Over $\mathbb{C}$ the answer is still somewhere between 19 and 23.
- **$3\times 2$ by $2\times m$.** [Jason Yang with GPT-6](https://arxiv.org/abs/2609.14393) proved lower bounds that match the Hopcroft–Kerr upper bounds for $m \le 6$, so the ranks 15, 20, 25 and 30 are now known exactly.
- **$4 \times 4$** is still open: 48 multiplications over $\mathbb{C}$ (and with rational coefficients [in any characteristic except 2](https://arxiv.org/abs/2506.13242)) and 47 over $\mathbb{F}_2$.

## 5. What This Means in Practice

For GPUs almost nothing changes. cuBLAS computes its $n^3$ on tensor cores, algorithms with an exponent around $9/4$ are galactic, and the only fast algorithm that is sometimes used in practice is still Strassen's. So the [task](/posts/matrix-multiplication#6-algorithm-engineering-task-for-students) from the previous post is still relevant: on real hardware, speed is determined by memory, caches and parallelism, not by the number of multiplications.

It's also important that the lower bound is proved in the algebraic model. It says nothing about bit-level algorithms, for example in the Word RAM model.

But now we know where the limit is. Any $O(n^{\omega})$ in complexity bounds (solving linear systems, the determinant, transitive closure of a graph) now means $O(n^{2.25 + \varepsilon})$. And if the lower bound is correct, the research programs that tried to prove $\omega = 2$ hit a wall. For example, the conjectures of the Cohn–Umans group-theoretic approach, which would imply $\omega = 2$, turn out to be false.

## 6. Final Thoughts

In the previous post, AI saved one multiplication for $4\times 4$, i.e. 2%. A year later, an AI model closed a 57-year-old question about the exponent, and the answer turned out not to be the one most people were betting on. In less than a month, people worked through the upper bound, rewrote it in their own way, and made it constructive. It's 13 pages long and can easily be presented at a seminar. Shpilka's exposition is written exactly for students with no background, highly recommended. The lower bound is still waiting for humanity to work through it.

## 7. Tasks for Students

1. **Evaluation and interpolation.** Implement polynomial multiplication with $a + b - 1$ multiplications via evaluation at points and interpolation. Compare the accuracy in `double` for the nodes $0, 1, 2, \ldots$ and for roots of unity as the degree grows, and explain the difference. Compare the speed with Karatsuba and FFT.
2. **Degeneration by hand.** Build the tensor $C(2,7)$ as a 3D array, apply the weights from the figure above, and check that exactly three $C(2,2)$ blocks remain as $\varepsilon \to 0$. Repeat for other $a$ and $h$.
3. **Bounds via LP.** Write the tripling and concavity inequalities together with $F(1, b) = b$, $F(a,b) = F(b,a)$ and $F(a,b) \ge \max(a,b)$ as a linear program on the grid $1 \le a, b \le N$, and find the smallest possible value of $F(a,a)$. Compare it with $\Lambda_a$. For which smallest $a$ does the bound on $\omega$ become better than $2.3712$?

</div>

<script>
(function () {
  var titles = {
    ru: 'Показатель умножения матриц равен 9/4',
    en: 'The Matrix Multiplication Exponent Is 9/4'
  };
  var storageKey = 'mm-nine-fourths-post-lang';
  var queryLang = new URL(window.location.href).searchParams.get('lang');
  var savedLang;
  try { savedLang = localStorage.getItem(storageKey); } catch (_) {}

  function updateToc(lang) {
    document.querySelectorAll('#toc-sidebar-nav .toc-link, #mobile-toc .toc-link').forEach(function (link) {
      var heading = document.getElementById(decodeURIComponent(link.hash.slice(1)));
      var section = heading && heading.closest('[data-mm94-content]');
      var item = link.closest('li');
      if (item && section) item.hidden = section.dataset.mm94Content !== lang;
    });
    var label = document.getElementById('toc-pill-label');
    if (label) label.textContent = lang === 'ru' ? 'В этом посте' : 'On this page';
  }

  function setLang(lang) {
    if (lang !== 'en') lang = 'ru';
    try { localStorage.setItem(storageKey, lang); } catch (_) {}
    document.querySelectorAll('[data-mm94-content]').forEach(function (section) {
      section.classList.toggle('mm94-hidden', section.dataset.mm94Content !== lang);
    });
    document.querySelectorAll('[data-mm94-language]').forEach(function (button) {
      button.setAttribute('aria-pressed', String(button.dataset.mm94Language === lang));
    });
    var h1 = document.querySelector('article header h1');
    if (h1) h1.textContent = titles[lang];
    document.title = document.title.replace(/^[\s\S]*?(?= \| )/, titles[lang]);
    document.documentElement.lang = lang;
    if (document.readyState === 'loading') {
      document.addEventListener('DOMContentLoaded', function () { updateToc(lang); }, { once: true });
    } else {
      updateToc(lang);
    }
  }

  setLang(queryLang === 'ru' || queryLang === 'en' ? queryLang : savedLang || 'ru');
  document.querySelectorAll('[data-mm94-language]').forEach(function (button) {
    button.addEventListener('click', function () {
      var lang = button.dataset.mm94Language;
      setLang(lang);
      var url = new URL(window.location.href);
      url.searchParams.set('lang', lang);
      url.hash = '';
      history.replaceState(null, '', url);
    });
  });
})();
</script>
