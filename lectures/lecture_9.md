---
title: "Линейная алгебра"
subtitle: "Замена базиса как линейное отображение."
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
        incremental: true
        include-in-header: ../files/xeheader.tex  # Custom LaTeX commands and preamble
---

## Обратные элементы 

## Обратная матрица

::: {.callout-definition}
## Обратная матрица
Для квадратной матрицы $A$ размера $n \times n$ **обратной матрицей** называется матрица $A^{-1}$ такая, что:

$$A \cdot A^{-1} = A^{-1} \cdot A = I_n$$

где $I_n$ — единичная матрица размера $n \times n$.
:::

Обратная матрица существует **только** для невырожденных (обратимых) матриц. Матрица $A$ невырождена тогда и только тогда, когда:

\begin{itemize}
\item $\det(A) \neq 0$
\item Столбцы матрицы $A$ линейно независимы
\item Строки матрицы $A$ линейно независимы
\item Система $Ax = 0$ имеет только тривиальное решение $x = 0$
\item Для любого вектора $b$ система $Ax = b$ имеет единственное решение
\end{itemize}

Если иначе, то матрица $A$ называется **вырожденной** или **сингулярной** и обратной не имеет.


## Формула для матрицы 2x2

### Общая формула
Для матрицы $A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$:

$$A^{-1} = \frac{1}{\det(A)} \begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$$

где $\det(A) = ad - bc$

## Линейные отображения и векторные пространства
### Минимальная визуализация

\begin{center}
\begin{tikzpicture}
    % Top notation
    \node[above] at (2.5,2.5) {$\varphi: \mathbb{V} \longrightarrow \mathbb{W}$};
    
    % V set with three elements
    \draw[thick, fill=blue!10] (0,0) circle (1.2);
    \node[above] at (0,1.4) {$\mathbb{V}$};
    \node[below] at (0,-1.5) {Basis $B = \{v_1, \,v_2\}$};
    
    % Elements in V
    \fill[red] (-0.2,0.5) circle (2pt);
    \node[left] at (-0.3,0.5) {$x$};
    
    \fill[green] (-0.2,-0.4) circle (2pt);
    \node[below] at (-0.2,-0.5) {$v_1$};
    
    \fill[blue] (0.4,0.2) circle (2pt);
    \node[below] at (0.4,0.1) {$v_2$};

    % W set with five elements (larger circle)
    \draw[thick, fill=green!10] (5,0) circle (1.8);
    \node[above] at (5,2.0) {$\mathbb{W}$};
    \node[below] at (5,-2.2) {Basis $C = \{\omega_1, \,\omega_2\}$};
    
    % Elements in W
    \fill[red] (4.5,1.0) circle (2pt);
    \node[right] at (4.5,1.0) {$\varphi(x)$};
    
    \fill[green] (4.8,-1.3) circle (2pt);
    \node[right] at (4.9,-1.3) {$\varphi(v_1)$};
    
    \fill[blue] (4.3,0.2) circle (2pt);
    \node[right] at (4.4,0.2) {$\varphi(v_2)$};
    
    \fill[brown] (4.2,-0.8) circle (2pt);
    \node[left] at (4.1,-0.8) {$\omega_1$};
    
    \fill[orange] (5.8,-0.8) circle (2pt);
    \node[right] at (5.9,-0.8) {$\omega_2$};
  
    % Arrows connecting elements
    \draw[thick, ->] (-0.1,0.5) .. controls (2.5, 1.0) .. (4.3,1.0);
    \draw[thick, ->] (-0.1,-0.4) .. controls (1.5, -0.8) and (3.0,-1.0) .. (4.6,-1.3);
    \draw[thick, ->] (0.5,0.2) .. controls (2.8, 0.1) .. (4.1,0.2);
\end{tikzpicture}
\end{center}

## Замена базиса сквозь призму линейного отображения

Давайте рассмотрим самое простое отображение, которое не делает ничего, кроме как находит копию элемента (identity transformation, тождественное преобразование):


\begin{center}
\begin{minipage}{0.6\textwidth}
\begin{align*}
    \varphi: \mathbb{V} \longrightarrow \mathbb{W}, \; \mathbb{W} = \mathbb{V}, \\
    \text{such that } \forall x \in \mathbb{V} \, \varphi(x) = x \in \mathbb{W}
\end{align*}
\begin{tikzpicture}
    \draw[thick, fill=blue!10] (0,0) circle (1.0);
    \node[above] at (0,1.2) {$\mathbb{V}$};
    \node at (0,-0.3) {$[x]_B$};
    \fill[red] (0,0) circle (2pt);

    \draw[thick, fill=green!10] (4,0) circle (1.0);
    \node[above] at (4,1.2) {$\mathbb{W}$};
    \node at (4,-0.3) {$[x]_C$};
    \fill[red] (4,0) circle (2pt);
  
    \draw[thick, ->] (1.1,0.4) .. controls (2, 0.7) and (2,0.7) .. (2.9,0.4) node[midway, above] {$\varphi$};

    \node at (2,0) {$\mathbb{V} = \mathbb{W}$};
\end{tikzpicture}
\end{minipage}
\hfill
\begin{minipage}{0.35\textwidth}
\begin{center}
\includegraphics[width=0.8\textwidth]{actions_meme.jpeg}
\end{center}
\end{minipage}
\end{center}

Пусть в пространстве $\mathbb{V}$ у нас действует базис $B = \{v_1, v_2\}$, а в пространстве $\mathbb{W}$ действует базис $C = \{ \omega_1, \omega_2 \}$.

## Замена базиса сквозь призму линейного отображения

Матрицу линейного отображения мы уже умеем собирать: её столбцы — координаты образов базисных векторов, и

$$
[\varphi(x)]_C = A_{\varphi,\, B \rightarrow C}\,[x]_B,
\qquad
A_{\varphi,\, B \rightarrow C}
=
\begin{pmatrix}
| & | \\
[\varphi(v_1)]_C & [\varphi(v_2)]_C \\
| & |
\end{pmatrix}.
$$

Для тождественного отображения $\varphi(x) = x$ образы базисных векторов совпадают с самими векторами: $\varphi(v_i) = v_i$. Столбцы — это координаты векторов базиса $B$ в базисе $C$:

\begin{gather*}
[v_{\textcolor{red}{1}}]_C = \vtwo{a_{\textcolor{violet}{1}\textcolor{red}{1}}}{a_{\textcolor{violet}{2}\textcolor{red}{1}}},
\qquad
[v_{\textcolor{red}{2}}]_C = \vtwo{a_{\textcolor{violet}{1}\textcolor{red}{2}}}{a_{\textcolor{violet}{2}\textcolor{red}{2}}}.
\end{gather*}

## Замена базиса сквозь призму линейного отображения

::: {.callout-tip}
## Матрица замены координат
Пусть $B = \{v_1,\ldots, v_n\}$ и $C = \{\omega_1, \ldots, \omega_n\}$ — два базиса одного и того же пространства. Матрица замены координат $A_{B \rightarrow C}$ строится из координат векторов базиса $B$ в базисе $C$:

$$
A_{B \rightarrow C} = \begin{pmatrix} | & | & \cdots & | \\ [v_1]_C & [v_2]_C & \cdots & [v_n]_C \\ | & | & \cdots & | \end{pmatrix}.
$$
:::

::: {.callout-note}
## Почему это важно

Матрица для identity transformation помогает нам связать координаты одного и того же элемента $x$ в двух разных базисах. Эту формулу также называют формулой замены координат.

$$
[x]_C = A_{B \rightarrow C}[x]_B.
$$

Обратный переход — это обратная матрица: $A_{C \rightarrow B} = A_{B \rightarrow C}^{-1}$, и $[x]_B = A_{C \rightarrow B}[x]_C$.
:::

## Пример

Найдите координатный вектор для:

\begin{enumerate}
\item[(a)] Вектора $x = \begin{pmatrix} 1 \\ 1 \end{pmatrix}$ в базисе $\mathcal{B} = \{b_1, b_2\}$ пространства $\mathbb{R}^2$, если $b_1 = \begin{pmatrix} 2 \\ -4 \end{pmatrix}$, $b_2 = \begin{pmatrix} 3 \\ 8 \end{pmatrix}$.
\item[(b)] Вектора $p(x) = 4 + 5x$ в базисе $U = \{u_1, u_2\}$ пространства $\mathbb{R}[x, 1]$, если $u_1 = 1 + 2x$, $u_2 = -2 - 3x$.
\end{enumerate}

## Пример

В пространстве $\mathbb{R}^2$ задан базис $B = \{b_1, b_2\}$, где $b_1 = \begin{pmatrix} 1 \\ 1 \end{pmatrix}$, $b_2 = \begin{pmatrix} 2 \\ 1 \end{pmatrix}$.

\begin{enumerate}
\item[(a)] Найдите матрицу перехода $P_{B \to S}$ от базиса $B$ к стандартному базису $S$ пространства $\mathbb{R}^2$.
\item[(b)] Найдите матрицу перехода $P_{S \to B}$ от стандартного базиса $S$ к базису $B$.
\end{enumerate}

## Пример
