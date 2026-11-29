---
title: "Линейная алгебра"
subtitle: "Линейные отображения и их матричное представление."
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
        include-in-header: ../files/xeheader.tex  # Custom LaTeX commands and preamble
---

## Линейные отображения
### Введение и мотивация

\begin{center}
\begin{tikzpicture}
    \draw[thick, fill=blue!10] (0,0) circle (1.0);
    \node[above] at (0,1.2) {$\mathbb{V}$};
    \node at (0,-0.3) {$[x]_B$};
    \fill[red] (0,0) circle (2pt);

    \draw[thick, fill=green!10] (4,0) circle (1.0);
    \node[above] at (4,1.2) {$\mathbb{W}$};
    \node at (3.8,-0.3) {$[\varphi(x)]_C$};
    \fill[red] (4,0) circle (2pt);
  
    \draw[thick, ->] (1.1,0.4) .. controls (2, 0.7) and (2,0.7) .. (2.9,0.4) node[midway, above] {$\varphi$};
\end{tikzpicture}
\end{center}

## Линейные отображения

::: {.callout-note}
## Определение

Пусть $V, W$ — векторные пространства. Отображение $\varphi: V \rightarrow W$ называется \textit{линейным}, если
\begin{enumerate}
    \item $\varphi(\mathbf{u}+\mathbf{v})=\varphi(\mathbf{u})+\varphi(\mathbf{v})$ для всех $\mathbf{u}, \mathbf{v} \in V$

    \item $\varphi(\alpha \mathbf{v})=\alpha \varphi(\mathbf{v})$ для всех $\mathbf{v} \in V$ и всех скаляров $\alpha \in \mathbb{R}$.
\end{enumerate}
Свойства 1 и 2 вместе иногда объединяют в одно:
$$
\varphi(\alpha \mathbf{u}+\beta \mathbf{v})=\alpha \varphi(\mathbf{u})+\beta \varphi(\mathbf{v}), \quad \forall \mathbf{u}, \mathbf{v} \in V, \quad \forall \alpha, \beta \in \mathbb{R}.
$$
:::

## Аналитическое представление отображения

Линейное отображение можно задавать аналитически по-разному в зависимости от природы элементов пространства.

\begin{itemize}
    \item \textbf{Координатные пространства.} Для $\mathbb{V}=\mathbb{R}^n$ и $\mathbb{W}=\mathbb{R}^m$ отображение задают формулами для компонент образа:
    $$
    \varphi\begin{pmatrix}x_1\\ \vdots\\ x_n\end{pmatrix}
    =
    \begin{pmatrix}
    f_1(x_1,\ldots,x_n)\\
    \vdots\\
    f_m(x_1,\ldots,x_n)
    \end{pmatrix},
    $$
    где каждая функция $f_i$ является линейной комбинацией компонент $x_1,\ldots,x_n$ вектора аргумента.

    \item \textbf{Полиномиальные пространства.} Для $\mathbb{R}[x,k]$ отображение задают правилом над коэффициентами полинома, например:
    $$
    \varphi(a+bx)=6a+7bx.
    $$
    Здесь вход и выход --- полиномы, но коэффициенты преобразуются по линейному правилу.

    \item \textbf{Пространства матриц.} Для $M_{p\times q}(\mathbb{R})$ отображение задают формулой над элементами матрицы, например через линейные комбинации её строк/столбцов или через умножение слева/справа на фиксированные матрицы:
    $$
    \varphi(X)=AX,\qquad \text{или}\qquad \varphi(X)=XA.
    $$
\end{itemize}

## Матричное представление линейного отображения
### Основные действующие лица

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

## Матричное представление линейного отображения

- На этом этапе мы подключаем аппарат линейной алгебры и предполагаем, что в пространствах $\mathbb{V}$ и $\mathbb{W}$. Предположим, что $\varphi: V \rightarrow W$, набор векторов $B = \{v_1, v_2\}$ образует базис в $\mathbb{V}$, а набор векторов $C = \{\omega_1, \omega_2 \}$ образует базис в $\mathbb{W}$.

- Мы хотим исследовать, как $\varphi$ действует на произвольный $x \in \mathbb{V}$. 
По свойствам базиса можем представить $x$ как:
$$
    x = x_1 v_1 + x_2 v_2, \quad [x]_B = \vtwo{x_1}{x_2}
$$
И используем это разложение вместе со свойствами линейного преобразования:
$$
   \varphi(x) = \varphi(x_1 v_1 + x_2 v_2) = x_1 \varphi(v_1) + x_2 \varphi(v_2).
$$

- Вывод: чтобы узнать результат действия функции $\varphi(x)$ достаточно только знать, как функция действует на базисные векторы пространства $\mathbb{V}$ в нашем примере это $\varphi(v_1)$, $\varphi(v_2)$. Помните, что $\varphi(v_1)$, $\varphi(v_2)$ — это тоже \textit{векторы}, \textit{т.е.} абстрактные элементы, жители векторного пространства $W$.

## Матричное представление линейного отображения
Теперь обратим внимание на пространство $\mathbb{W}$. Там действует свой базис $C$, и можно посмотреть
на элементы $\varphi(v_1)$, $\varphi(v_2)$ относительно этого базиса:

\begin{gather*}
\varphi(v_{\textcolor{red}{1}}) = a_{\textcolor{violet}{1}\textcolor{red}{1}} \omega_{\textcolor{violet}{1}} + a_{\textcolor{violet}{2}\textcolor{red}{1}} \omega_{\textcolor{violet}{2}},
\quad
\left[\varphi(v_{\textcolor{red}{1}})\right]_C = \vtwo{a_{\textcolor{violet}{1}\textcolor{red}{1}}}{a_{\textcolor{violet}{2}\textcolor{red}{1}}}, \\
\varphi(v_{\textcolor{red}{2}}) = a_{\textcolor{violet}{1} \textcolor{red}{2}} \omega_{\textcolor{violet}{1}} + a_{\textcolor{violet}{2} \textcolor{red}{2}} \omega_{\textcolor{violet}{2}},
\quad
\left[\varphi(v_{\textcolor{red}{2}})\right]_C = \vtwo{a_{\textcolor{violet}{1}\textcolor{red}{2}}}{a_{\textcolor{violet}{2}\textcolor{red}{2}}}
\end{gather*}

Вернемся к $\varphi(x) = x_{\textcolor{red}{1}} \varphi(v_{\textcolor{red}{1}}) + x_{\textcolor{red}{2}} \varphi(v_{\textcolor{red}{2}})$.
Подставим полученные выше разложения по базису $C$.

\begin{gather*}
\varphi(x) = x_{\textcolor{red}{1}} \left( a_{\textcolor{violet}{1}\textcolor{red}{1}} \omega_{\textcolor{violet}{1}} + a_{\textcolor{violet}{2}\textcolor{red}{1}} \omega_{\textcolor{violet}{2}} \right) + x_{\textcolor{red}{2}} \left( a_{\textcolor{violet}{1} \textcolor{red}{2}} \omega_{\textcolor{violet}{1}} + a_{\textcolor{violet}{2} \textcolor{red}{2}} \omega_{\textcolor{violet}{2}} \right) =\\
\left(a_{\textcolor{violet}{1}\textcolor{red}{1}} x_{\textcolor{red}{1}} + a_{\textcolor{violet}{1} \textcolor{red}{2}} x_{\textcolor{red}{2}} \right) \omega_{\textcolor{violet}{1}} + \left( a_{\textcolor{violet}{2}\textcolor{red}{1}} x_{\textcolor{red}{1}} + a_{\textcolor{violet}{2} \textcolor{red}{2}} x_{\textcolor{red}{2}} \right) \omega_{\textcolor{violet}{2}} =
\gamma_1 \omega_{\textcolor{violet}{1}} + \gamma_2 \omega_{\textcolor{violet}{2}} 
\end{gather*}

Мы получили разложение элемента $\varphi(x)$ по базису пространства $\mathbb{W}$. Можем записать координаты как:

\begin{equation*}
    \left[ \varphi(x) \right]_C = \vtwo{\gamma_1}{\gamma_2} = \vtwo{a_{\textcolor{violet}{1}\textcolor{red}{1}} x_{\textcolor{red}{1}} + a_{\textcolor{violet}{1} \textcolor{red}{2}} x_{\textcolor{red}{2}}}{a_{\textcolor{violet}{2}\textcolor{red}{1}} x_{\textcolor{red}{1}} + a_{\textcolor{violet}{2} \textcolor{red}{2}} x_{\textcolor{red}{2}}}
\end{equation*}

## Умножение матрицы на вектор... снова...
Наконец:
$$
    \left[ \varphi(x) \right]_{C} = 
    \begin{pmatrix}
        a_{\textcolor{violet}{1}\textcolor{red}{1}} & a_{\textcolor{violet}{1} \textcolor{red}{2}} \\
        a_{\textcolor{violet}{2}\textcolor{red}{1}} & a_{\textcolor{violet}{2} \textcolor{red}{2}} \\
    \end{pmatrix}
    \begin{pmatrix}
        x_{\textcolor{red}{1}}\\
        x_{\textcolor{red}{2}}
    \end{pmatrix} = A_{\varphi} \left[x \right]_{B}.
$$

Wow! Мы получили связь аргумента и значения функции в координатной форме через матрично-векторное умножение.

Матрица, которая для этого используется, строится из координатных столбцов, которые мы нашли ранее:
$$
    A_{\varphi} = \begin{pmatrix} | & |  \\ [\varphi(v_{\textcolor{red}{1}})]_C & [\varphi(v_{\textcolor{red}{2}})]_C \\ | & |  \end{pmatrix}
$$

В этом этюде мы посмотрели, как получается такая матрица в самом простом случае, когда размерности пространства аргументов и пространства значений совпадают и равны двум: $\dim \mathbb{V} = \dim \mathbb{W} = 2$.

На следующем слайде приведен финальный результат для общего случая,
а набросок вывода можно посмотреть в конце презентации.

## Матричное представление линейного отображения

::: {.callout-tip}
## Матрица линейного отображения
Пусть $\varphi: \mathbb{V} \rightarrow \mathbb{W}$ — линейное отображение, набор векторов $B = \{v_1,\ldots, v_n\}$ образует базис в $\mathbb{V}$, а набор векторов $C = \{\omega_1, \ldots, \omega_m\}$ образует базис в $\mathbb{W}$. Тогда матрица линейного отображения $L_{\varphi, \,(B,C)}$ строится:

$$
    L_{\varphi, \,(B,C)} = \begin{pmatrix} | & | & \cdots & | \\ [\varphi(v_1)]_C & [\varphi(v_2)]_C & \cdots & [\varphi(v_n)]_C \\ | & | & \cdots & | \end{pmatrix},
$$
:::

::: {.callout-note}
## Почему это важно

Это позволяет получать связь аргумент-значение не в исходной природе объектов
(функции, матрицы, etc.), а в более простой и удобной координатной форме.
Теперь связь осуществляется через mat-vec:
$$
[\varphi(x)]_C = L_{\varphi,\,(B,C)}[x]_B.
$$
:::


## Пример
### Отображение между координатными пространствами
Дано линейное отображение $\varphi: \mathbb{V} \to \mathbb{W}$, $\mathbb{V} = \mathbb{W} = \mathbb{R}^2$:
$$
\varphi\begin{pmatrix} x_1 \\ x_2 \end{pmatrix}
=
\begin{pmatrix} 3x_1 + x_2 \\ x_1 - 2x_2 \end{pmatrix}.
$$

Найдите матрицу $L_\varphi$, которая реализует $\varphi$ в паре стандартных базисов.

## Решение
### Отображение между координатными пространствами

Работаем в паре стандартных базисов:
$$
B=C=\left\{
\mathbf{e}_1=\begin{pmatrix}1\\0\end{pmatrix},\;
\mathbf{e}_2=\begin{pmatrix}0\\1\end{pmatrix}
\right\}.
$$

Всегда в подобных задачах нам необходимо узнать, как функция действует на базисные элементы из пространства аргументов $\mathbb{V}$, а потом разложить их образы по базису, который действует в пространстве значений $\mathbb{W}$.

Пусть вас не смущает тривиальность на некоторых шагах решения - в координатных пространствах в стандартных базисах координаты совпадают с тем, что лежит в векторе, поэтому все ощущается подозрительно просто.

\textbf{1. Образ первого базисного вектора.}
$$
\mathbf{e}_1=\begin{pmatrix}1\\0\end{pmatrix}
\;\Longrightarrow\;
\varphi(\mathbf{e}_1)=
\begin{pmatrix}
3\cdot1+0\\
1-2\cdot0
\end{pmatrix}
=
\begin{pmatrix}
3\\1
\end{pmatrix}.
$$
Теперь разложим $\varphi(\mathbf{e}_1)$ по стандартному базису пространства значений $\mathbb{W}$:
$$
\varphi(\mathbf{e}_1)=
\textcolor{violet}{3}\,\mathbf{e}_1+\textcolor{violet}{1}\,\mathbf{e}_2,
\qquad
[\varphi(\mathbf{e}_1)]_C=
\begin{pmatrix}
\textcolor{violet}{3}\\
\textcolor{violet}{1}
\end{pmatrix}.
$$

## Решение
### Отображение между координатными пространствами

\textbf{2) Образ второго базисного вектора.}
$$
\mathbf{e}_2=\begin{pmatrix}0\\1\end{pmatrix}
\;\Longrightarrow\;
\varphi(\mathbf{e}_2)=
\begin{pmatrix}
3\cdot0+1\\
0-2\cdot1
\end{pmatrix}
=
\begin{pmatrix}
1\\-2
\end{pmatrix}.
$$
Разложение образа по стандартному базису:
$$
\varphi(\mathbf{e}_2)=
\textcolor{violet}{1}\,\mathbf{e}_1+\textcolor{violet}{(-2)}\,\mathbf{e}_2,
\qquad
[\varphi(\mathbf{e}_2)]_C=
\begin{pmatrix}
\textcolor{violet}{1}\\
\textcolor{violet}{-2}
\end{pmatrix}.
$$

\textbf{3) Собираем матрицу линейного отображения из координатных столбцов.}
$$
A_{\varphi}
=
\begin{pmatrix}
\big| & \big| \\
[\varphi(\mathbf{e}_1)]_C & [\varphi(\mathbf{e}_2)]_C \\
\big| & \big|
\end{pmatrix}
=
\begin{pmatrix}
\textcolor{violet}{3} & \textcolor{violet}{1}\\
\textcolor{violet}{1} & \textcolor{violet}{-2}
\end{pmatrix}.
$$


## Пример
### Отображение между функциональными векторными пространствами

Рассмотрим линейное отображение
$$
\varphi: \mathbb{V}\to\mathbb{W}, \qquad \mathbb{V}=\mathbb{W}=\mathbb{R}[x,1],
$$
заданное формулой
$$
\varphi(a+bx)=6a+7bx.
$$

Найдите матрицу $A_\varphi$, которая реализует $\varphi$ в паре стандартных базисов.

## Решение
### Отображение между функциональными векторными пространствами

Работаем в стандартных базисах:
$$
B=C=\{1,\,x\}.
$$

По методике сначала находим образы базисных векторов аргумента.

\textbf{1) Образ первого базисного вектора.}
$$
v_1=1=1+0x
\;\Longrightarrow\;
\varphi(v_1)=\varphi(1+0x)=6\cdot1+7\cdot0\,x=6.
$$
Разложение по базису $C=\{1,x\}$:
$$
\varphi(v_1)=\textcolor{violet}{6}\cdot 1+\textcolor{violet}{0}\cdot x,
\qquad
[\varphi(v_1)]_C=
\begin{pmatrix}
\textcolor{violet}{6}\\
\textcolor{violet}{0}
\end{pmatrix}.
$$

## Решение
### Отображение между функциональными векторными пространствами

\textbf{2) Образ второго базисного вектора.}
$$
v_2=x=0+1x
\;\Longrightarrow\;
\varphi(v_2)=\varphi(0+1x)=6\cdot0+7\cdot1\,x=7x.
$$
Разложение по базису $C=\{1,x\}$:
$$
\varphi(v_2)=\textcolor{violet}{0}\cdot 1+\textcolor{violet}{7}\cdot x,
\qquad
[\varphi(v_2)]_C=
\begin{pmatrix}
\textcolor{violet}{0}\\
\textcolor{violet}{7}
\end{pmatrix}.
$$

\textbf{3) Собираем матрицу из координатных столбцов.}
$$
A_{\varphi}
=
\begin{pmatrix}
\big| & \big| \\
[\varphi(v_1)]_C & [\varphi(v_2)]_C \\
\big| & \big|
\end{pmatrix}
=
\begin{pmatrix}
\textcolor{violet}{6} & \textcolor{violet}{0}\\
\textcolor{violet}{0} & \textcolor{violet}{7}
\end{pmatrix}.
$$

## Матричное представление линейного отображения
### Общий многомерный случай

Предположим, что существует линейное преобразование $\varphi: \mathbb{V} \rightarrow \mathbb{W}$, набор векторов $B = \{v_1,\ldots, v_n\}$ образует базис в $\mathbb{V}$, а набор векторов $C = \{\omega_1, \ldots, \omega_m \}$ образует базис в $\mathbb{W}$.

Мы хотим исследовать, как $\varphi$ действует на произвольный $x \in \mathbb{V}$.

$$
    x = x_1 v_1 + \ldots + x_n v_n,
$$
$$
   \varphi(x) = \varphi(x_1 v_1 + \ldots + x_n v_n) = x_1 \varphi(v_1) + \ldots + x_n \varphi(v_n).
$$

Помните, что $\varphi(v_1), \ldots, \varphi(v_n)$ — это \textit{векторы}, \textit{т.е.} абстрактные жители векторного пространства $\mathbb{W}$.

## Матричное представление линейного отображения
### Общий многомерный случай

Давайте посмотрим на $\varphi(v_1), \ldots, \varphi(v_n)$ в базисе $C$:

\begin{gather*}
\varphi(v_{\textcolor{red}{1}}) = a_{\textcolor{violet}{1}\textcolor{red}{1}} \omega_{\textcolor{violet}{1}} + a_{\textcolor{violet}{2}\textcolor{red}{1}} \omega_{\textcolor{violet}{2}} + \ldots + a_{\textcolor{violet}{m}\textcolor{red}{1}} \omega_{\textcolor{violet}{m}}, \\
\varphi(v_{\textcolor{red}{2}}) = a_{\textcolor{violet}{1} \textcolor{red}{2}} \omega_{\textcolor{violet}{1}} + a_{\textcolor{violet}{2} \textcolor{red}{2}} \omega_{\textcolor{violet}{2}} + \ldots + a_{\textcolor{violet}{m} \textcolor{red}{2}} \omega_{\textcolor{violet}{m}}, \\
\vdots \\
\varphi(v_{\textcolor{red}{n}}) = a_{\textcolor{violet}{1} \textcolor{red}{n}} \omega_{\textcolor{violet}{1}} + a_{\textcolor{violet}{2} \textcolor{red}{n}} \omega_{\textcolor{violet}{2}} + \ldots + a_{\textcolor{violet}{m} \textcolor{red}{n}} \omega_{\textcolor{violet}{m}}
\end{gather*}

Теперь вернемся к $\varphi(x) = x_{\textcolor{red}{1}} \varphi(v_{\textcolor{red}{1}}) + \ldots + x_{\textcolor{red}{n}} \varphi(v_{\textcolor{red}{n}})$.

\begin{gather*}
\varphi(x) = x_{\textcolor{red}{1}} \left( a_{\textcolor{violet}{1}\textcolor{red}{1}} \omega_{\textcolor{violet}{1}} + \ldots + a_{\textcolor{violet}{m}\textcolor{red}{1}} \omega_{\textcolor{violet}{m}} \right) + x_{\textcolor{red}{2}} \left( a_{\textcolor{violet}{1} \textcolor{red}{2}} \omega_{\textcolor{violet}{1}} + \ldots + a_{\textcolor{violet}{m} \textcolor{red}{2}} \omega_{\textcolor{violet}{m}} \right)\\
+ x_{\textcolor{red}{n}} \left( a_{\textcolor{violet}{1} \textcolor{red}{n}} \omega_{\textcolor{violet}{1}} + \ldots + a_{\textcolor{violet}{m} \textcolor{red}{n}} \omega_{\textcolor{violet}{m}} \right)\\
\end{gather*}

## Матричное представление линейного отображения
### Общий многомерный случай

\begin{gather*}
\varphi(x) = x_{\textcolor{red}{1}} \left( a_{\textcolor{violet}{1}\textcolor{red}{1}} \omega_{\textcolor{violet}{1}} + \ldots + a_{\textcolor{violet}{m}\textcolor{red}{1}} \omega_{\textcolor{violet}{m}} \right) + x_{\textcolor{red}{2}} \left( a_{\textcolor{violet}{1} \textcolor{red}{2}} \omega_{\textcolor{violet}{1}} + \ldots + a_{\textcolor{violet}{m} \textcolor{red}{2}} \omega_{\textcolor{violet}{m}} \right)\\
+ x_{\textcolor{red}{n}} \left( a_{\textcolor{violet}{1} \textcolor{red}{n}} \omega_{\textcolor{violet}{1}} + \ldots + a_{\textcolor{violet}{m} \textcolor{red}{n}} \omega_{\textcolor{violet}{m}} \right)\\
= \left(a_{\textcolor{violet}{1}\textcolor{red}{1}} x_{\textcolor{red}{1}} + a_{\textcolor{violet}{1} \textcolor{red}{2}} x_{\textcolor{red}{2}} + \ldots + a_{\textcolor{violet}{1} \textcolor{red}{n}} x_{\textcolor{red}{n}} \right) \omega_{\textcolor{violet}{1}} + \left( a_{\textcolor{violet}{2}\textcolor{red}{1}} x_{\textcolor{red}{1}} + a_{\textcolor{violet}{2} \textcolor{red}{2}} x_{\textcolor{red}{2}} + \ldots + a_{\textcolor{violet}{2} \textcolor{red}{n}} x_{\textcolor{red}{n}} \right) \omega_{\textcolor{violet}{2}}\\
+ \left( a_{\textcolor{violet}{m}\textcolor{red}{1}} x_{\textcolor{red}{1}} + a_{\textcolor{violet}{1} \textcolor{red}{2}} x_{\textcolor{red}{2}} + \ldots + a_{\textcolor{violet}{m} \textcolor{red}{n}} x_{\textcolor{red}{n}} \right) \omega_{\textcolor{violet}{m}}
\end{gather*}

## Умножение матрицы на вектор... снова...
Наконец:
$$
    \left[ \varphi(x) \right]_{C} = 
    \begin{pmatrix}
        a_{\textcolor{violet}{1}\textcolor{red}{1}} & a_{\textcolor{violet}{1} \textcolor{red}{2}} & \ldots & a_{\textcolor{violet}{1} \textcolor{red}{n}}\\
        a_{\textcolor{violet}{2}\textcolor{red}{1}} & a_{\textcolor{violet}{2} \textcolor{red}{2}} & \ldots & a_{\textcolor{violet}{2} \textcolor{red}{n}}\\
        \vdots & \vdots & \vdots & \vdots\\
        a_{\textcolor{violet}{m}\textcolor{red}{1}} & a_{\textcolor{violet}{m} \textcolor{red}{2}} & \ldots & a_{\textcolor{violet}{m} \textcolor{red}{n}}
    \end{pmatrix}
    \begin{pmatrix}
        x_{\textcolor{red}{1}}\\
        x_{\textcolor{red}{2}}\\
        \vdots\\
        x_{\textcolor{red}{n}}
    \end{pmatrix} = A_{\varphi} \left[x \right]_{B}.
$$
