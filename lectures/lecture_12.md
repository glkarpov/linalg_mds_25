---
title: "Линейная алгебра"
subtitle: "Скалярное произведение и ортогональность. Спектральное разложение. Мотивация для SVD."
institute: "Прикладные нейросетевые технологии, ФКН ВШЭ."
author: "Глеб Карпов"
format: 
    beamer:
        pdf-engine: xelatex
        aspectratio: 169
        fontsize: 9pt
        theme: Singapore
        fonmttheme: serif
        section-titles: true
        incremental: false
        include-in-header: ../files/xeheader.tex
---

## Пространства со скалярным произведением

::: {.callout-def}
#### Скалярное произведение

Пусть $\mathbb{V}$ — векторное пространство. Скалярное произведение на $\mathbb{V}$ — это функция, которая каждой паре векторов $\mathbf{x}, \mathbf{y}$ сопоставляет скаляр $(\mathbf{x}, \mathbf{y})$ или $\langle \mathbf{x}, \mathbf{y} \rangle$ так, что выполняются свойства ниже.
:::

\begin{enumerate}
\item Симметричность: $(\mathbf{x}, \mathbf{y})=(\mathbf{y}, \mathbf{x})$,
\item Линейность: $(\alpha \mathbf{x}+\beta \mathbf{y}, \mathbf{z})=\alpha(\mathbf{x}, \mathbf{z})+\beta(\mathbf{y}, \mathbf{z})$,
\item Неотрицательность: $(\mathbf{x}, \mathbf{x}) \geq 0$ для всех $\mathbf{x}$,
\item Невырожденность: $(\mathbf{x}, \mathbf{x})=0$ тогда и только тогда, когда $\mathbf{x}=\mathbf{0}$.
\end{enumerate}

## Скалярное произведение в $\mathbb{R}^n$

::: {.callout-def}
#### Стандартное скалярное произведение

Для $\mathbf{u}, \mathbf{v} \in \mathbb{R}^n$:
$$
\mathbf{u} \cdot \mathbf{v}
=
\sum_{i=1}^{n} u_i v_i
=
\mathbf{u}^{\mathsf{T}} \mathbf{v}.
$$
:::

Геометрический смысл:
$$
\mathbf{u} \cdot \mathbf{v} = \|\mathbf{u}\|\,\|\mathbf{v}\|\,\cos\theta,
$$
где $\theta$ — угол между векторами.

Обозначения эквивалентны:
$$
\mathbf{u}^{\mathsf{T}} \mathbf{v}
=
\langle \mathbf{u}, \mathbf{v} \rangle
=
\left( \mathbf{u}, \mathbf{v}  \right)
=
\mathbf{u} \cdot \mathbf{v}.
$$

## Норма

**Свойства нормы:**

\begin{enumerate}
\item Однородность: $\|\alpha \mathbf{v}\|=|\alpha|\,\|\mathbf{v}\|$,
\item Неравенство треугольника: $\|\mathbf{u}+\mathbf{v}\| \leq\|\mathbf{u}\|+\|\mathbf{v}\|$,
\item Неотрицательность: $\|\mathbf{v}\| \geq 0$,
\item Невырожденность: $\|\mathbf{v}\|=0$ тогда и только тогда, когда $\mathbf{v}=\mathbf{0}$.
\end{enumerate}

::: {.callout-def}
#### Норма и нормированное пространство

Если каждому вектору $\mathbf{v}$ сопоставлено число $\|\mathbf{v}\|$, удовлетворяющее свойствам 1–4, то эта функция называется **нормой**, а пространство — **нормированным**.
:::

## Разные виды норм

Из скалярного произведения всегда получается норма:
$$
\|\mathbf{v}\| = \sqrt{(\mathbf{v}, \mathbf{v})}.
$$

В $\mathbb{R}^n$ удобно смотреть на целое семейство — $p$-нормы ($p\ge 1$):
$$
\|\mathbf{x}\|_p = \Bigl(\sum_{k=1}^n |x_k|^p\Bigr)^{1/p}.
$$

Частные случаи:
\begin{itemize}
\item $p=1$: $\|\mathbf{x}\|_1 = \sum_{k=1}^n |x_k|$;
\item $p=2$: $\|\mathbf{x}\|_2 = \sqrt{x_1^2 + \cdots + x_n^2}$ (евклидова; совпадает с нормой из скалярного произведения);
\item $p=\infty$: $\|\mathbf{x}\|_\infty = \max_k |x_k|$ (предел при $p\to\infty$).
\end{itemize}

## Ортогональность

::: {.callout-def}
#### Определение

Два вектора $\mathbf{u}$ и $\mathbf{v}$ ортогональны, если $(\mathbf{u}, \mathbf{v})=0$.
Запись: $\mathbf{u} \perp \mathbf{v}$.

Набор ортонормирован, если векторы попарно ортогональны и $\|\mathbf{q}_i\|_2=1$.
:::

Для ортогональных векторов верно тождество Пифагора:
$$
\|\mathbf{u}+\mathbf{v}\|_2^2 = \|\mathbf{u}\|_2^2 + \|\mathbf{v}\|_2^2.
$$

## Ортогональные матрицы

::: {.callout-def}
#### Определение

Квадратная матрица $Q$ называется ортогональной, если
$$
Q^{\mathsf{T}} Q = I.
$$
Эквивалентно: $Q^{-1} = Q^{\mathsf{T}}$.
:::

Столбцы такой матрциы $Q$ — ортонормированный базис  в пространстве $\mathbb{R}^n$.

Умножение на $Q$ сохраняет евклидовы длины: $\|Qx\|_2 = \|x\|_2$.

## Пример

Возьмём поворот на $90^\circ$:
$$
Q
=
\begin{pmatrix}
0 & -1 \\
1 & \;\;0
\end{pmatrix},
\qquad
Q^{\mathsf{T}}
=
\begin{pmatrix}
0 & 1 \\
-1 & 0
\end{pmatrix}.
$$

Проверка определения:
$$
Q^{\mathsf{T}} Q
=
\begin{pmatrix}
0 & 1 \\
-1 & 0
\end{pmatrix}
\begin{pmatrix}
0 & -1 \\
1 & \;\;0
\end{pmatrix}
=
\begin{pmatrix}
1 & 0 \\
0 & 1
\end{pmatrix}
= I.
$$

Столбцы $Q$: $\vtwo{0}{1}$ и $\vtwo{-1}{0}$ — ортонормированы.
На векторе $x=\vtwo{3}{4}$:
$$
Qx = \vtwo{-4}{3},
\qquad
\|x\|_2=5=\|Qx\|_2.
$$


## Собственные векторы

::: {.callout-def}
#### Определение

Ненулевой вектор $v$ — собственный вектор матрицы $A$, если
$$
A v = \lambda v
$$
для некоторого скаляра $\lambda$ (собственное значение).
:::

Геометрия: образ $Av$ лежит на той же прямой, что и $v$.

## Почему требуем вырожденную СЛУ?

Перепишем условие $Av = \lambda v$:
$$
Av - \lambda v = 0
\quad\Longleftrightarrow\quad
(A - \lambda I)v = 0.
$$

Это **однородная** СЛУ относительно неизвестного $v$.

- Однородная система **всегда** имеет нулевое решение $v=\mathbf{0}$.
- Но собственный вектор по определению **ненулевой**: $v\neq\mathbf{0}$.
- Значит нам нужны такие $\lambda$, при которых есть **нетривиальное** решение.

Нетривиальное решение у однородной системы есть тогда и только тогда, когда столбцы матрицы линейно зависимы. Эквивалентно:
$$
\det(A - \lambda I) = 0.
$$

Корни этого уравнения — все возможные собственные значения $\lambda$. Для каждого такого $\lambda$ решаем $(A-\lambda I)v=0$ и берём ненулевой вектор из решения.

## Пример

$$
A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix},
\qquad
A - \lambda I
=
\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}
-
\lambda
\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}
=
\begin{pmatrix} 2-\lambda & 1 \\ 1 & 2-\lambda \end{pmatrix}.
$$

$$
\det(A-\lambda I) = (2-\lambda)^2 - 1 = (\lambda-1)(\lambda-3).
$$

Собственные значения: $\lambda_1=1$, $\lambda_2=3$.
Соответствующие направления: $v^{(1)}=\vtwo{1}{-1}$, $v^{(2)}=\vtwo{1}{1}$.

## Базис из собственных векторов

Пусть у $A \in \mathbb{R}^{n \times n}$ есть $n$ линейно независимых собственных векторов $v_1,\ldots,v_n$ с числами $\lambda_1,\ldots,\lambda_n$.

Положим столбцы в матрицу $P = [v_1 \,|\, \cdots \,|\, v_n]$ и построим квадратную диагональную матрицу $\Lambda = \operatorname{diag}(\lambda_1,\ldots,\lambda_n)$.

Тогда условия $A v_i = \lambda_i v_i$ для всех $i=1,\ldots,n$ сразу записываются как $AP = P\Lambda$:

\begin{center}
\begin{tikzpicture}[>=latex, scale=0.95]
  \tikzset{
    mat/.style={draw, very thick, rounded corners=2pt},
    lab/.style={font=\small}
  }

  % --- left: A · P ---
  \draw[mat, fill=gray!15] (0,0) rectangle (1.35,1.35);
  \node at (0.675,0.675) {$A$};

  \node at (1.7,0.675) {\Large$\cdot$};

  % P: two colored columns
  \fill[blue!25] (2.05,0) rectangle (2.7,1.35);
  \fill[violet!30] (2.7,0) rectangle (3.35,1.35);
  \draw[mat] (2.05,0) rectangle (3.35,1.35);
  \node[lab] at (2.375,0.675) {$v_1$};
  \node[lab] at (3.025,0.675) {$v_2$};
  \node[above, lab] at (2.7,1.35) {$P$};

  \node at (3.85,0.675) {\Large$=$};

  % --- right: P · Λ ---
  \fill[blue!25] (4.35,0) rectangle (5.0,1.35);
  \fill[violet!30] (5.0,0) rectangle (5.65,1.35);
  \draw[mat] (4.35,0) rectangle (5.65,1.35);
  \node[lab] at (4.675,0.675) {$v_1$};
  \node[lab] at (5.325,0.675) {$v_2$};
  \node[above, lab] at (5.0,1.35) {$P$};

  \node at (6.0,0.675) {\Large$\cdot$};

  % Λ: diagonal entries colored to match columns; zeros off-diagonal
  \draw[mat, fill=gray!8] (6.35,0) rectangle (7.7,1.35);
  \node[lab, text=blue!70!black] at (6.7,1.0) {$\lambda_1$};
  \node[lab, text=violet!80!black] at (7.35,0.35) {$\lambda_2$};
  \node[lab, gray] at (7.35,1.0) {$0$};
  \node[lab, gray] at (6.7,0.35) {$0$};
  \node[above, lab] at (7.025,1.35) {$\Lambda$};

  \node at (8.2,0.675) {\Large$=$};

  % result: scaled columns
  \fill[blue!25] (8.7,0) rectangle (9.55,1.35);
  \fill[violet!30] (9.55,0) rectangle (10.4,1.35);
  \draw[mat] (8.7,0) rectangle (10.4,1.35);
  \node[lab] at (9.125,0.675) {$\lambda_1 v_1$};
  \node[lab] at (9.975,0.675) {$\lambda_2 v_2$};
\end{tikzpicture}
\end{center}

Так как $P$ обратима (столбцы линейно независимы), эквивалентно получаем:
$$
A = P \Lambda P^{-1},
\qquad
\Lambda = P^{-1} A P.
$$

## Связь со сменой базисов

Вспомним формулу изменения матрицы отображения при смене базисов.
Если взять одну и ту же пару $B=C=P$ (базис собственных векторов и в аргументе, и в образе):

\begin{align*}
L_{\varphi,\,(B,C)} &= C^{-1} L_{\varphi} B \\
L_{\varphi,\,(P)} & = P^{-1} L_{\varphi} P \\
\Lambda & = P^{-1} A P.
\end{align*}

То есть $\Lambda$ — матрица того же отображения $\varphi$ в базисе собственных векторов: в нём матрица **диагональна**.

## Спектральное разложение

::: {.callout-note}
## Спектральное разложение

Представление $A = P \Lambda P^{-1}$ называют **спектральным разложением**.

Здесь $P=[v_1\,|\,\cdots\,|\,v_n]$: столбцы — координаты собственных векторов в стандартном базисе.

В нотации из предыдущих занятий: если $S$ — стандартный базис, $B$ — базис собственных векторов, то
$$
P = P_{B \rightarrow S}, \qquad P^{-1} = P_{S \rightarrow B}.
$$

Если $A$ — матрица $\varphi$ в стандартных базисах, то $\Lambda$ — матрица того же $\varphi$ в базисе $B$.
:::

## Пример: собственные векторы и смена базиса

Возьмём матрицу $A$ и собственные векторы $v^{(1)}, v^{(2)}$ из примера выше.
Базис $B = \{v^{(1)}, v^{(2)}\}$, матрица перехода из $B$ в стандартный базис $S$:

$$
P = P_{B \rightarrow S} = \begin{pmatrix} 1 & 1 \\ -1 & 1 \end{pmatrix}.
$$

По формуле смены базисов для одной и той же пары $(B)$ в аргументе и образе:

$$
\Lambda = L_{\varphi,\,(B)} = P^{-1} A\, P.
$$

Прямое умножение даёт

$$
\begin{pmatrix}
\tfrac{1}{2} & -\tfrac{1}{2} \\
\tfrac{1}{2} & \tfrac{1}{2}
\end{pmatrix}
\begin{pmatrix}
2 & 1 \\
1 & 2
\end{pmatrix}
\begin{pmatrix}
1 & 1 \\
-1 & 1
\end{pmatrix}
=
\begin{pmatrix}
\tfrac{1}{2} & -\tfrac{1}{2} \\
\tfrac{1}{2} & \tfrac{1}{2}
\end{pmatrix}
\begin{pmatrix}
1 & 3 \\
-1 & 3
\end{pmatrix}
=
\begin{pmatrix}
1 & 0 \\
0 & 3
\end{pmatrix}.
$$

## Мотивация для движения дальше
### Или почему спектральное разложение может нас ограничивать

Спектральное разложение $A = P\Lambda P^{-1}$ требует **хорошей квадратной** матрицы: нужны $n$ линейно независимых собственных векторов.

Но матрица отображения может быть прямоугольной ($m\neq n$),
или квадратной, но при этом недиагонализуемой -
очень много разных ограчничений.

Нужен инструмент, который работает **для любой** $A\in\mathbb{R}^{m\times n}$ и так же даёт «диагональный» вид.

## Сингулярное разложение матрицы
### SVD - Singular Value Decomposition
::: {.callout-note}
## Определениие

Для любой $A\in\mathbb{R}^{m\times n}$ ранга $r$ существуют ортогональные
$U\in\mathbb{R}^{m\times m}$, $V\in\mathbb{R}^{n\times n}$ и числа
$\sigma_1\ge\cdots\ge\sigma_r>0$ такие, что
$$
A = U\Sigma V^{\mathsf{T}},
$$
где $\Sigma\in\mathbb{R}^{m\times n}$ имеет $\sigma_i$ на главной диагонали и нули вне неё.
:::

::: {.callout-def}
#### Ранг матрицы

$\operatorname{rank} A$ — максимальное число линейно независимых столбцов $A$.

Эквивалентно: число ведущих элементов (столбцов с пивотом) в ступенчатой форме $A$.
:::
