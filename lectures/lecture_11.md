---
title: "Линейная алгебра"
subtitle: "Изменение матрицы линейного отображения при изменении базисов."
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

## Напоминание: матрица линейного отображения

Матрицу линейного отображения мы уже умеем собирать. Пусть $\varphi: \mathbb{V} \rightarrow \mathbb{W}$, базис $B = \{v_1,\ldots, v_n\}$ действует в пространстве аргументов $\mathbb{V}$, а базис $C = \{\omega_1, \ldots, \omega_m\}$ — в пространстве значений $\mathbb{W}$. Столбцы — координаты образов базисных векторов:

$$
L_{\varphi,\,(B,C)}
=
\begin{pmatrix}
| & | & \cdots & | \\
[\varphi(v_1)]_C & [\varphi(v_2)]_C & \cdots & [\varphi(v_n)]_C \\
| & | & \cdots & |
\end{pmatrix},
\quad
L_{\varphi,\,(B,C)} \in \mathbb{R}^{m \times n}.
$$

Связь аргумента и значения в координатах — это mat-vec:

$$
[\varphi(x)]_C = L_{\varphi,\,(B,C)}[x]_B.
$$

## Случай стандартных базисов

Если в $\mathbb{V}$ и $\mathbb{W}$ выбраны стандартные базисы $S^v = \{s^v_1, \ldots, s^v_n\}$ и $S^w = \{s^w_1, \ldots, s^w_m\}$, индексы базисов у координат опускают, а матрицу пишут как $L_\varphi$:

$$
L_{\varphi}
=
\begin{pmatrix}
| & | & \cdots & | \\
[\varphi(s^v_1)] & [\varphi(s^v_2)] & \cdots & [\varphi(s^v_n)] \\
| & | & \cdots & |
\end{pmatrix},
\qquad
[\varphi(x)] = L_{\varphi}[x].
$$

Здесь $[\varphi(s^v_i)]$ — координаты образа $s^v_i$ в стандартном базисе $S^w$. Именно эта матрица привязана к паре $(S^v, S^w)$.

## Чувствительность матрицы к выбору пары базисов
### Пример

Построенная матрица работает только с той парой базисов, для которой её собрали.

$$
\varphi: \mathbb{R}^2 \longrightarrow \mathbb{R}^2, \quad
\varphi \vtwo{x_1}{x_2} = \vtwo{x_1 + x_2}{2x_2 - x_1}.
$$

Работаем в паре стандартных базисов:
$$
S^v = S^w = \left\{
\mathbf{e}_1 = \begin{pmatrix} 1 \\ 0 \end{pmatrix},\;
\mathbf{e}_2 = \begin{pmatrix} 0 \\ 1 \end{pmatrix}
\right\}.
$$

\textbf{1. Образ первого базисного вектора.}
$$
\mathbf{e}_1 = \begin{pmatrix} 1 \\ 0 \end{pmatrix}
\;\Longrightarrow\;
\varphi(\mathbf{e}_1) =
\begin{pmatrix}
1 + 0 \\
2 \cdot 0 - 1
\end{pmatrix}
=
\begin{pmatrix}
1 \\ -1
\end{pmatrix}.
$$
Разложим $\varphi(\mathbf{e}_1)$ по стандартному базису пространства значений:
$$
\varphi(\mathbf{e}_1) =
\textcolor{violet}{1}\,\mathbf{e}_1 + \textcolor{violet}{(-1)}\,\mathbf{e}_2,
\qquad
[\varphi(\mathbf{e}_1)]_{S^w} =
\begin{pmatrix}
\textcolor{violet}{1} \\
\textcolor{violet}{-1}
\end{pmatrix}.
$$

## Чувствительность матрицы к выбору пары базисов
### Пример

\textbf{2. Образ второго базисного вектора.}
$$
\mathbf{e}_2 = \begin{pmatrix} 0 \\ 1 \end{pmatrix}
\;\Longrightarrow\;
\varphi(\mathbf{e}_2) =
\begin{pmatrix}
0 + 1 \\
2 \cdot 1 - 0
\end{pmatrix}
=
\begin{pmatrix}
1 \\ 2
\end{pmatrix}.
$$
Разложение образа по стандартному базису:
$$
\varphi(\mathbf{e}_2) =
\textcolor{violet}{1}\,\mathbf{e}_1 + \textcolor{violet}{2}\,\mathbf{e}_2,
\qquad
[\varphi(\mathbf{e}_2)]_{S^w} =
\begin{pmatrix}
\textcolor{violet}{1} \\
\textcolor{violet}{2}
\end{pmatrix}.
$$

\textbf{3. Собираем матрицу из координатных столбцов.}
$$
L_\varphi
=
\begin{pmatrix}
\big| & \big| \\
[\varphi(\mathbf{e}_1)]_{S^w} & [\varphi(\mathbf{e}_2)]_{S^w} \\
\big| & \big|
\end{pmatrix}
=
\begin{pmatrix}
\textcolor{violet}{1} & \textcolor{violet}{1} \\
\textcolor{violet}{-1} & \textcolor{violet}{2}
\end{pmatrix}.
$$

## Чувствительность матрицы к выбору пары базисов
### Пример

Возьмём $x = \vtwo{1}{1}$. Настоящий образ: $\varphi(x) = \vtwo{2}{1}$.

В базисе $B = \{v_1, v_2\}$, где $v_1 = \vtwo{1}{1}$, $v_2 = \vtwo{0}{1}$, разложим тот же вектор:
$$
x = \textcolor{violet}{1}\, v_1 + \textcolor{violet}{0}\, v_2,
\qquad
[x]_B =
\begin{pmatrix}
\textcolor{violet}{1} \\
\textcolor{violet}{0}
\end{pmatrix}.
$$

Подставим эти координаты в матрицу стандартных базисов:

$$
L_\varphi [x]_B
=
\begin{pmatrix} 1 & 1 \\ -1 & 2 \end{pmatrix}
\vtwo{1}{0}
=
\vtwo{1}{-1}
\neq
\vtwo{2}{1}
=
\varphi(x).
$$


## Изменение матрицы отображения при изменении базисов пространств

\begin{center}
{\small $S$ — стандартный базис того пространства, которому принадлежит вектор.}
\end{center}

\vspace{-0.4em}

\begin{center}
\definecolor{spaceV}{RGB}{70,130,230}
\definecolor{spaceY}{RGB}{245,175,40}
\definecolor{spaceW}{RGB}{40,165,120}
\definecolor{mapStd}{RGB}{35,135,185}
\definecolor{mapBC}{RGB}{95,90,190}
\resizebox{!}{0.74\textheight}{%
\begin{tikzpicture}[scale=1.0]
    \coordinate (Vtop) at (0,4.0);
    \coordinate (Wtop) at (10.0,4.0);
    \coordinate (Vbot) at (0,-4.0);
    \coordinate (Wbot) at (10.0,-4.0);

    \draw[thick, fill=spaceV!28] (Vtop) circle (1.45);
    \node at (Vtop) {\Large $\mathbb{V}$};
    \node[above] at (0,5.65) {\large Basis $S$ (standard)};

    \draw[thick, fill=spaceW!30] (Wtop) circle (1.45);
    \node at (Wtop) {\Large $\mathbb{W}$};
    \node[above] at (10.0,5.65) {\large Basis $S$ (standard)};

    \draw[thick, fill=spaceV!28] (Vbot) circle (1.45);
    \node at (Vbot) {\Large $\mathbb{V}$};
    \node[below] at (0,-5.65) {\large Basis $B=\{v_1,\ldots,v_n\}$};

    \draw[thick, fill=spaceW!30] (Wbot) circle (1.45);
    \node at (Wbot) {\Large $\mathbb{W}$};
    \node[below] at (10.0,-5.65) {\large Basis $C=\{\omega_1,\ldots,\omega_m\}$};

    \draw[thick, ->, mapStd!75!black, line width=1.5pt]
        (1.55,4.0) -- (8.45,4.0);

    \node[
        draw, thick, rounded corners=8pt,
        fill=mapStd!34,
        align=center,
        inner sep=5pt
    ] at (5.0,5.2) {%
        $\varphi$ in standard bases\\[0.12em]
        {\small $[\varphi(x)]_{S} = L_{\varphi}\,[x]_{S}$}
    };

    \draw[thick, ->, mapBC!75!black, line width=1.5pt]
        (1.55,-4.0) -- (8.45,-4.0);

    \node[
        draw, thick, rounded corners=8pt,
        fill=mapBC!34,
        align=center,
        inner sep=5pt
    ] at (5.0,-5.2) {%
        $\varphi$ in bases $(B,C)$\\[0.12em]
        {\small $[\varphi(x)]_C = L_{\varphi,\,(B,C)}\,[x]_B$}
    };

    \draw[thick, ->, spaceV!70!black, line width=1.45pt]
        (-0.5,-2.45) .. controls (-1.55,-0.25) .. (-0.5,2.45);
    \draw[thick, ->, spaceV!70!black, line width=1.45pt]
        (0.5,2.45) .. controls (1.55,-0.25) .. (0.5,-2.45);

    \node[
        draw, thick, rounded corners=8pt,
        fill=spaceV!42,
        align=center,
        inner sep=4pt
    ] at (-2.9,1.20) {%
        $[x]_{S} = A_{B\to S}\,[x]_B$
    };

    \node[
        draw, thick, rounded corners=8pt,
        fill=spaceV!28,
        align=center,
        inner sep=4pt
    ] at (3.15,1.20) {%
        $[x]_B = A_{S\to B}\,[x]_{S}$\\[0.08em]
        {\footnotesize $=\bigl(A_{B\to S}\bigr)^{-1}$}
    };

    \draw[thick, ->, spaceW!70!black, line width=1.45pt]
        (9.5,2.45) .. controls (8.45,-0.25) .. (9.5, -2.45);
    \draw[thick, ->, spaceW!70!black, line width=1.45pt]
        (10.5, -2.45) .. controls (11.55,-0.25) .. (10.5, 2.45);

    \node[
        draw, thick, rounded corners=8pt,
        fill=spaceW!50!spaceY!40,
        align=center,
        inner sep=4pt
    ] at (12.9,-1.20) {%
        $[y]_{S} = A_{C\to S}\,[y]_C$
    };

    \node[
        draw, thick, rounded corners=8pt,
        fill=spaceY!50!spaceW!40,
        align=center,
        inner sep=4pt
    ] at (6.85,-1.20) {%
        $[y]_C = A_{S\to C}\,[y]_{S}$\\[0.08em]
        {\footnotesize $=\bigl(A_{C\to S}\bigr)^{-1}$}
    };
\end{tikzpicture}%
}
\end{center}

## Изменение матрицы отображения при изменении базисов пространств

Если мы знаем матрицу для пары стандартных базисов, как найти матрицу в паре базисов $B, C$, не строя эту матрицу по определению?

\definecolor{spaceV}{RGB}{70,130,230}
\definecolor{spaceY}{RGB}{245,175,40}
\definecolor{spaceW}{RGB}{40,165,120}
\definecolor{mapStd}{RGB}{35,135,185}
\definecolor{mapBC}{RGB}{95,90,190}
\definecolor{compCol}{RGB}{150,90,200}

\vspace{0.15em}

\begin{center}
\colorbox{spaceV!42}{$B\to S:\ [x]_S = A_{B\to S}[x]_B$}
\quad
\colorbox{mapStd!34}{$\varphi:\ [\varphi(x)]_S = L_{\varphi}[x]_S$}
\quad
\colorbox{spaceW!50!spaceY!40}{$C\to S:\ [\varphi(x)]_S = A_{C\to S}[\varphi(x)]_C$}
\end{center}

- Подставим эти три перехода в формулу стандартных базисов:
\begin{center}
\colorbox{spaceY!28!white}{%
$\colorbox{spaceW!50!spaceY!40}{$A_{C\to S}[\varphi(x)]_C$}
=
\colorbox{mapStd!36}{$L_{\varphi}$}
\colorbox{spaceV!42}{$A_{B\to S}[x]_B$}$%
}
\end{center}

- Умножим обе части слева на $\bigl(A_{C\to S}\bigr)^{-1}$:
$$
\underbrace{\bigl(A_{C\to S}\bigr)^{-1} A_{C\to S}}_{I}[\varphi(x)]_C
=
\bigl(A_{C\to S}\bigr)^{-1} L_{\varphi} A_{B\to S}[x]_B
$$

- Сравним с прямой записью $[\varphi(x)]_C = L_{\varphi,\,(B,C)}[x]_B$:
\begin{center}
\fcolorbox{compCol!80!black}{white}{%
$\colorbox{mapBC!42}{$L_{\varphi,\,(B,C)}$}
=
\colorbox{spaceW!50!spaceY!40}{$\bigl(A_{C\to S}\bigr)^{-1}$}
\colorbox{mapStd!36}{$L_{\varphi}$}
\colorbox{spaceV!42}{$A_{B\to S}$}$%
}
\end{center}

## Пример
### Смена базиса у уже известного отображения

$$
\varphi \vtwo{x_1}{x_2} = \vtwo{3x_1 + x_2}{x_1 - 2x_2},
\qquad
L_\varphi = \begin{pmatrix} 3 & 1 \\ 1 & -2 \end{pmatrix}.
$$

Базис $B = \{v_1, v_2\}$, где $v_1 = \vtwo{1}{1}$, $v_2 = \vtwo{1}{2}$. Матрица перехода в стандартный:
$$
B =
\begin{pmatrix}
\big| & \big| \\
v_1 & v_2 \\
\big| & \big|
\end{pmatrix}
=
\begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}.
$$

\textbf{Задача 1.} Меняем базис только у аргумента: значения остаются в стандартном $S^w$.
Найти $L_{\varphi,\,(B,\, S^w)}$.

## Пример
### Задача 1: через формулу $C^{-1} L_\varphi B$

Значения остаются в стандартном базисе $\Rightarrow$ $C = I$, значит $C^{-1} = I$.
Формула упрощается до
$$
L_{\varphi,\,(B,\, S^w)} = L_\varphi B.
$$

Перемножаем:
$$
L_{\varphi,\,(B,\, S^w)}
=
\begin{pmatrix} 3 & 1 \\ 1 & -2 \end{pmatrix}
\begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}
=
\begin{pmatrix}
\textcolor{violet}{4} & \textcolor{violet}{5} \\
\textcolor{violet}{-1} & \textcolor{violet}{-3}
\end{pmatrix}.
$$

Столбцы этой матрицы — как раз $[\varphi(v_1)]_{S^w}$ и $[\varphi(v_2)]_{S^w}$:
$$
\varphi(v_1) = \vtwo{4}{-1},
\qquad
\varphi(v_2) = \vtwo{5}{-3}.
$$

## Пример
### Задача 1: сверка на векторе

\textbf{Сверка на $x = \vtwo{1}{0}$.}
Аналитический образ: $\varphi(x) = \vtwo{3}{1}$.

Координаты аргумента в базисе $B$: решаем $B[x]_B = x$,
$$
\begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}
\begin{pmatrix} \alpha \\ \beta \end{pmatrix}
=
\vtwo{1}{0}
\;\Longrightarrow\;
[x]_B =
\begin{pmatrix}
\textcolor{violet}{2} \\
\textcolor{violet}{-1}
\end{pmatrix}.
$$

Подставляем в новую матрицу:
$$
L_{\varphi,\,(B,\, S^w)}[x]_B
=
\begin{pmatrix} 4 & 5 \\ -1 & -3 \end{pmatrix}
\vtwo{2}{-1}
=
\vtwo{3}{1}
=
\varphi(x).
$$

## Пример
### Задача 2: оба базиса меняем на $B$

\textbf{Задача 2.} Значения тоже переводим в базис $C = B$. Найти $L_{\varphi,\,(B,\, C)}$.

По формуле $L_{\varphi,\,(B,\, C)} = C^{-1} L_\varphi B = B^{-1} L_{\varphi,\,(B,\, S^w)}$.

Сначала обратная к $B$:
$$
B^{-1}
=
\begin{pmatrix} 2 & -1 \\ -1 & 1 \end{pmatrix}.
$$

Тогда
$$
L_{\varphi,\,(B,\, C)}
=
\begin{pmatrix} 2 & -1 \\ -1 & 1 \end{pmatrix}
\begin{pmatrix} 4 & 5 \\ -1 & -3 \end{pmatrix}
=
\begin{pmatrix}
\textcolor{violet}{9} & \textcolor{violet}{13} \\
\textcolor{violet}{-5} & \textcolor{violet}{-8}
\end{pmatrix}.
$$

## Пример
### Задача 2: сверка на том же векторе

Снова $x = \vtwo{1}{0}$, $[x]_B = \vtwo{2}{-1}$, $\varphi(x) = \vtwo{3}{1}$.

Координаты образа в базисе $C = B$: решаем $B[\varphi(x)]_B = \varphi(x)$,
$$
\begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}
\begin{pmatrix} \alpha \\ \beta \end{pmatrix}
=
\vtwo{3}{1}
\;\Longrightarrow\;
[\varphi(x)]_B =
\begin{pmatrix}
\textcolor{violet}{5} \\
\textcolor{violet}{-2}
\end{pmatrix}.
$$

Mat-vec новой матрицы даёт то же:
$$
L_{\varphi,\,(B,\, C)}[x]_B
=
\begin{pmatrix} 9 & 13 \\ -5 & -8 \end{pmatrix}
\vtwo{2}{-1}
=
\vtwo{5}{-2}
=
[\varphi(x)]_B.
$$

## Слайд для записей
