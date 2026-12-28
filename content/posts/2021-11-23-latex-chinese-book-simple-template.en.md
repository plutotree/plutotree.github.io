---
title: A LaTeX Chinese Book Template
date: 2021-11-22 12:30:00 +0800
tags: [latex]
slug: latex-chinese-book-simple-template
---

A simplest template using `ctexbook`

- The title page has no page number;
- The table of contents page has no page number;
- Page numbering restarts for the main text;
- After fonts are set, it can run directly on [Overleaf](https://www.overleaf.com/);

The code is as follows:

```latex
\documentclass{ctexbook}

% Set page margins
\usepackage[margin=3.18cm,a4paper]{geometry}

% A specified font can be used on Overleaf
% \setmainfont{Caladea}

\pagestyle{headings}

\title{Romance of the Three Kingdoms}
\author{Luo Guanzhong}
\date{}

\begin{document}

% The title page does not need a page number
\maketitle
\thispagestyle{empty}

% The table of contents page does not need a page number
\tableofcontents
\thispagestyle{empty}

% Restart page numbering
\setcounter{page}{0}

\chapter{Three Heroes Swear Brotherhood in the Peach Garden; Heroes Win Their First Merit by Defeating the Yellow Turbans}

\noindent The Yangtze River rolls eastward, its waves washing away heroes.\\
Right and wrong, success and failure, all turn to nothing in a moment.\\
The green hills remain, as the sunset glows red again and again.\\
White-haired fishermen and woodcutters on the river isles are used to autumn moons and spring breezes.\\
A pot of cheap wine brings a joyful reunion.\\
How many events of past and present are left to idle talk and laughter.\\
------ To the tune of "The Immortal by the River"

It is said that the general trend of the world is that long division leads to unity, and long unity leads to division. At the end of the Zhou dynasty, the seven states contended and were annexed by Qin. After Qin fell, Chu and Han contended, and they were annexed by Han. The Han dynasty began when Emperor Gaozu slew the white serpent and rose in revolt, unifying the land. Later, Emperor Guangwu restored the dynasty. When it passed to Emperor Xian, it split into three kingdoms. Tracing the cause of the disorder, it probably began with Emperors Huan and Ling. Emperor Huan banned worthy men and trusted eunuchs. After Emperor Huan died, Emperor Ling ascended the throne, and Grand General Dou Wu and Grand Tutor Chen Fan assisted him together. At that time, eunuchs such as Cao Jie abused their power. Dou Wu and Chen Fan plotted to kill them, but the plan leaked, and they were instead killed. From then on, the eunuchs grew even more arrogant.

\chapter{Zhang Fei Whips the Inspector in Anger; Imperial Uncle He Plots to Kill the Eunuchs}

Now Dong Zhuo, styled Zhongying, was a native of Lintao in Longxi. He held the post of Administrator of Hedong and had always been arrogant. That day he slighted Xuande. Zhang Fei lost his temper and wanted to kill him.

\end{document}

```
