

% !TeX spellcheck = en_US
% \documentclass[journal]{IEEEtran}
%\documentclass[journal,12pt,draftclsnofoot,onecolumn]{IEEEtran}
\documentclass[journal]{IEEEtran}
%\documentclass[journal]{IEEEtran}
%\documentclass[journal]{IEEEtran}
\usepackage{graphicx}%\usepackage{graphicx}
\usepackage[cmex10]{amsmath}
\usepackage{amssymb} % \mathbb{}
%\usepackage{algorithm}
%\usepackage{algorithmic}
%\usepackage{amsmath}
\usepackage{epstopdf}
\usepackage{tabularx}
\usepackage{breqn}
\usepackage{bm}
\usepackage{cite}
\usepackage[normalem]{ulem}
\usepackage{graphicx}
\usepackage{subcaption}
\usepackage{authblk}
\usepackage{algorithmicx}
\usepackage[ruled]{algorithm}
\usepackage{algpseudocode}
%\usepackage{subfig}
%\usepackage{caption}
%\captionsetup[figure]{labelfont={bf,small},textfont={it,small}}
%\captionsetup[subfloat]{labelfont={bf,small},textfont={it,small},subrefformat=parens} 
\newcommand{\myfigref}[2]{~\ref{#1}.\subref{#2}}%
%\usepackage[justification=centering]{caption}
%\usepackage{subcaption}
\usepackage{lipsum}
\usepackage{multirow}
%\usepackage{caption}

%\usepackage[algo2e]{algorithm2e}
\usepackage{multicol}
\usepackage{float}
\usepackage{lipsum}
%\usepackage[utf8]{inputenc}
%\usepackage[vietnamese]{babel}
\usepackage{amsthm}




\pagestyle{empty}


\DeclareMathOperator*{\Max}{Max}
\DeclareGraphicsExtensions{.eps,.pdf,.png,.jpg}
\ifCLASSINFOpdf
\else
\fi
%\usepackage{algorithmic}
%\documentclass[conference]{IEEEtran}
%\usepackage{flushend}
%\usepackage{graphicx}%\usepackage{graphicx}
%\usepackage{amsmath}
%\usepackage{algorithm}
%\usepackage{amsmath}
\usepackage{epstopdf}
%\algsetup{linenosize=\small}
\usepackage[table,xcdraw]{xcolor}
\renewcommand\thesubsection{\Alph{subsection}}
\makeatletter
\def\ps@headings{%
	\def\@oddhead{\mbox{}\scriptsize\rightmark \hfil \thepage}%
	\def\@evenhead{\scriptsize\thepage \hfil \leftmark\mbox{}}%
	\def\@oddfoot{}%
	\def\@evenfoot{}}
\makeatother

\newcommand\Algphase[1]{%
	%	\vspace*{-.7\baselineskip}\Statex\hspace*{\dimexpr-\algorithmicindent-2pt\ relax}\rule{\textwidth}{0.4pt}%
	\Statex\hspace*{-\algorithmicindent}\textit{#1}%
	%	\vspace*{-.7\baselineskip}\Statex\hspace*{\dimexpr-\algorithmicindent-2pt\relax}\rule{\textwidth}{0.4pt}%
}
\newcommand\backmatter{\appendix
	\def\chaptermark##1{\markboth{%
			\ifnum  \c@secnumdepth > \m@ne  \@chapapp\ \thechapter:  \fi  ##1}{%
			\ifnum  \c@secnumdepth > \m@ne  \@chapapp\ \thechapter:  \fi  ##1}}%
	\def\sectionmark##1{\relax}}

\newcommand\Algphasenew[3]{%
	\Statex\hspace*{\dimexpr-\algorithmicindent-2pt\ }\rule{\textwidth}{0.4pt}%
	\Statex\hspace*{-\algorithmicindent}\textbf{#1\\}%
	\Statex\hspace*{\dimexpr-\algorithmicindent-2pt\relax}\rule{\textwidth}{0.4pt}%
}
\newtheorem{theorem}{\textbf{Theorem}}
\newtheorem{lemma}{Lemma}
\newtheorem{Definition}{\textbf{Definition}}
\newtheorem{Proposition}{\textbf{Proposition}}
\newtheorem{remark}{\textbf{Remark}}

\newcommand*{\TitleFont}{%
	\usefont{\encodingdefault}{\rmdefault}{n}{n}%
	\fontsize{20}{20}%
	\selectfont}
%\newcommand{\subsubfloat}[2]{%
%\begin{tabular}{@{}c@{}}#1\\#2\end{tabular}%
%	\renewcommand\cftappendixname{\appendixname}
%}
%\usepackage[titletoc]{appendix}

\begin{document}
%
% paper title
% can use linebreaks \\ within to get better formatting as desired
\title{Dynamic Resource Management of LTE-Unlicensed and Edge Computing for Mobile Blockchain Considering Backhaul Link Constraints}
%\title{Stackerlberg Game for NOMA}
% author names and affiliations
% use a multiple column layout for up to three different
% affiliations
%\author{Tai M. Ho and Choong Seon Hong\\
%Department of Computer Engineering, Kyung Hee University, 446-701, Republic of Korea\\
%Email:  $\lbrace$hmtai,cshong$\rbrace$@khu.ac.kr}

\maketitle


\begin{abstract}
%\boldmath
Topic:   \\
\end{abstract}
\begin{IEEEkeywords}
LTE-U, Mobile Edge Computing, Caching.
\end{IEEEkeywords}

\IEEEpeerreviewmaketitle

\section{Introduction}
\subsection{Introduction to LTE-Unlicensed}
% no \IEEEPARstart
{\color{gray} 
\indent \IEEEPARstart{A} {}ccording to the latest mobility report from the industry, the number of mobile-connected devices is growing exponentially and it is projected to reach 11.5 billion in 2020 \cite{nakamura2013trends}. Additionally, many new applications and services that run on smart mobile devices are being integrated into wireless networks. As a result, data traffic congestion will soon be expected in the current LTE-A systems that utilize the licensed spectrum from 700 MHz to 2.7 GHz. To address the issues of data traffic congestion and spectrum scarcity, LTE-Unlicensed technology is proposed as an extension of the LTE-A solution to improve the network capacity while continually providing excellent user experience to the customers \cite{zhang2015lte}. Using carrier aggregation (CA), it integrates the unlicensed spectrum (e.g., the WiFi's frequency bands) into the cellular network's licensed spectrum \cite{zhang2010carrier}.  
%This extension is known as Licensed Assisted Access (LAA) introduced in 3GPP.

\indent Coexistence with WiFi in the \emph{unlicensed spectrum} is a critical element in establishing a business case for the LTE-Unlicensed technology. Current projects on the LTE-Unlicensed include LTE-U, licensed assisted access (LAA), and MuLTEfire \cite{lteuforum,ratasuk2014lte}. These specific implementations depend on the frequency allocation policies for the 5GHz band, the regulatory requirements, and the WiFi band allocations of individual countries. A relatively simple mechanism for early deployment, the LTE-U does not require modifications to the existing LTE air interface protocol \cite{wang2017survey}. LTE-U specifically targets markets without listen-before-talk (LBT) regulation in the unlicensed spectrum such as in the U.S.A., China, and South Korea. In another way, LAA is the 3rd Generation Partnership Project (3GPP)'s effort to standardize the LTE operation in the WiFi bands. It uses a contention protocol known as LBT, which is mandated in some European countries and Japan, to coexist with WiFi devices on the same unlicensed band \cite{lteuforum,ratasuk2014lte,gu2016lte}. In both LTE-U and LAA, the reliable licensed radio links are used for the signaling and control messages, whereas the unlicensed links are for data transmission only. This is different from the MuLTEfire where unlicensed spectrum is used for signaling and control messages. In our work, the coexistence problem of LTE-Unlicensed and WiFi systems is studied in which \emph{LBT regulation} is implemented \cite{wang2017survey,chen2016coexistence}. 
}
\subsection{Introduction to Blockchain}

Some main characteristics of the mobile  Blockchain are listed in belows: 


{\color{gray} 
\begin{enumerate}
	\item Recently, electronic trading with digital transactions is being a one of most popular approach on the Internet. This approach can be performed with consensus that reached through trusted centralized authorities. 
	\item The "\emph{Bitcoin}, which is one popular digital cryptocurrency, can record and store all digital transactions in a decentralized append-only public ledger called "Blockchain". The Bitcoin is the first application of blockchain technologies.
	\item The benefit of the \emph{blockchain}: a transaction can take place in a decentralized fashion, which greatly save the cost and improve the efficiency.
	\item The \emph{blockchain application}: After the success of Bitcoin, it has been applied in many applications, such as access control systems [3], smart contracts [4][5], content delivery networks [6], cognitive radio networks [7], and smart grid powered systems [8], [9]. 
	\item The core issues of the blockchain is a computation process called mining. In the mining process, the transaction records are added into the blockchain via the solution of computational difficult problem, i.e., the proof-of-work puzzle. 
	\item The "\emph{miner}" is a set of participates that are used to confirm and secure the integrity and validity of transactions. The security of blockchain directly replies on the distributed consensus mechanism maintained by these miners [10]. 
	\item The typical consensus mechanism is introduced as follows. First, the miners consider and bundle a number of transactions that are processed to form a single "\emph{block}". The miner propagates (lan truyen) its mined block to the rest of the blockchain network as soon as it solves the puzzle (cau do hay su bao mat) in order to claim the mining reward.  Then, this block is verified by the majority of miners in this network, i.e., trying to reach consensus (su nhat tri, su lien ung).  After the propagated block reaches the consensus, it is successfully added into the globally-accessible distributed public ledger, i.e., blockchain. 
	\item The miner which mines a block receives the mining reward when the mined block is successfully added to the blockchain. This consensus mechanism added to the blockchain. 
	
	\item Blockchain has not been adopted widely in mobile applications. This is because blockchain mining needs to solve a proof-of-work puzzle, which is expensive to implement in mobile devices due to the high computing power need. 
	
	\item The mechanism for the blockchain in the proposed studied: considering the edge computing as a network enabler for the mobile blockchain. In this mechanism, an Edge computing Service Provider (ESP), is introduced to support proof-of-work puzzle offloading by using its edge computing nodes. 
	
	
\end{enumerate}


}

\subsection{Related Works of the block chain}

{\color{gray}
	\begin{enumerate}
		\item In [16], the miner's strategy is to choose the number of transactions to be included in a block. In this model, the proof-of-work puzzles for mining is modeled as a Poisson process. 
		\item In [17], the authors modeled the mining process as a sequential game where the miners compete for mining reward in sequentially among them. 
		\item And so on.
	\end{enumerate}
}

\subsection{Introduction to Mobile Blockchain}
{\color{gray}
	\begin{enumerate}
		\item Blockchain can be employed for mobile applications to support peer-to-peer (P2P) secure data services, e.g., P2P file transfer and P2P direct payment. 
		\item The blockchain process: The mining process is used to confirm and secure transactions to be stored in a block. This mining process is organized as a speed game among the miners with different computing powers. 
		\item The problem of the proof-of-work puzzle: Expensive to solve and takes high computing power, time, and energy. 
		\item The mission of the proof-of-work puzzle is considering a set fo transactions that are present in the network, solving a mathematical problem that depends on this set and propagating the result to the blockchain network for this solution to be checked and reach consensus. One all these steps are done successfully, the set of transactions proposed by the miner forms a block that is appended to the current blockchain. 
		\item The first miner which successfully obtains the solution of the puzzle and reach the consensus is considered to be the winner to which a certain reward is given. This is referred to as the speed game among the miners. In [29], have found that the puzzle cannot be handled efficiently using mobile devices. 
		\item Motivation: they introduce using the edge computing concept for offloading the mobile blockchain process, e.g., mining process [12]. 		
	\end{enumerate}		
			
}

\subsection{Chaining Mining with Edge Computing}

{\color{gray} 
	\begin{enumerate}
		\item We consider a mobile blockchain application. There is a group of N mobile users, i.e., the miners. Each mobile user runs mobile blockchain applications to record the transactions performed in the group. T
		\item There is an Edge computing Service Provider (ESP) deploying the edge computing units/nodes for the miners. The aforementioned proof-of-work puzzle can be offloaded to a nearby edge computing unit. 
		\item In particular, the edge computing units offer computing resources to mobile users, i.e., the miners which will be priced by the ESP. 
		\item Note that we assume the link between the mobile nodes and edge computing units are always secured which can be achieved by some security solutions. 
		\item The ESP, i.e., the sells the edge computing services, and the miner, i.e., the buyers, access and consume this service from the nearby edge computing unit. 
	\end{enumerate}	
}


\subsection{Related Works and Motivations}
{\color{gray} 
It is important to meet the transmission quality for both LTE-Unlicensed users and WiFi users in the face of \emph{co-channel interference} \cite{wang2017survey}. The works of \cite{cavalcante2013performance,babaei2015impact,paiva2013physical} confirm the performance degradation when the LTE cellular networks operate in the WiFi band. Meanwhile, the Carrier-Sensed Multiple Access (CSMA) protocol in the WiFi system is only designed for low interference scenarios. In traditional WiFi transmission, the interference level must be less than the energy detection threshold to avoid backoff processes for the WiFi users. Specifically, with limited unlicensed bands, some cellular network operators deploying LTE-Unlicensed may use unlicensed bands of the WiFi access points of other network operators. In this case, LTE-Unlicensed transmissions should not cause considerable interference on the existing WiFi transmissions. As well, the interference from the co-channel WiFi uses and other LTE-Unlicensed users may deteriorate the LTE-Unlicensed users' performance.  

\indent To address the \emph{coexistence} issues of multiple LTE-Unlicensed/WiFi systems, interference management and efficient unlicensed spectrum utilization are key \cite{gu2016lte,wang2017survey,chen2016coexistence}. In the blank sub-frame technique, when LTE-Unlicensed/WiFi users operate at the same time on the same unlicensed channel, the WiFi users are designed to access the channel during the LTE blank sub-frame \cite{almeida2013enabling, zhang2015coexistence}. On the other hand, the channel selection technique enables the LTE-Unlicensed users to seek the empty unlicensed channels as well as allowing the WiFi APs to search for the least congested channels \cite{abinader2014enabling}. When there is no clean channel being available, the LTE-Unlicensed network can perform power control at the LTE-Unlicensed base stations and users to mitigate undue interference at the WiFi system \cite{chaves2013lte}. Here, the LTE-Unlicensed users control their transmission power based on information from the presence and proximity estimations of the WiFi users, to avoid strong interference to the WiFi system. Thus, it is critical to efficiently allocate the unlicensed band and to adjust the transmit power of multiple LTE-Unlicensed users, to achieve the highest utilization, while satisfying service demands for both cellular and WiFi users. 

\indent References \cite{zhang2016multi,xu2015lower, gu2016lte, gu2015exploiting} ensure the possible coexistence between the LTE-Unlicensed and WiFi systems in the unlicensed spectrum by \emph{avoiding interference} at the WiFi access points. The requirements of LBT in LTE-Unlicensed systems can be met by the underlay cognitive radio solution \cite{7890361,Haijun_join_c_p_2015}. Here, $\text{LTE-Unlicensed}$ users operate in the unlicensed band of the WiFi system while the overall interference generated by the LTE-Unlicensed users on the same channel is kept below a given threshold. Similarly, the works of \cite{chaves2013lte} and \cite{xu2015lower} investigate the interference-controlled power allocation problem in LTE-Unlicensed systems. In \cite{chaves2013lte}, a power control plan with an interference-aware power operating point is devised to balance the LTE-Unlicensed and WiFi performances in the uplink data transmission. In \cite{xu2015lower}, a successive cap-limited water-filling method is proposed to handle the interference to WiFi system. However, the problem of subchannel allocation in the unlicensed channels is not considered in these studies. In \cite{zhang2016multi}, a coordinated hierarchical game is formulated to model the multi-operator spectrum sharing in LTE-Unlicensed systems. A multi-leader multi-follower Stackelberg game framework is developed to analyze the interaction among multiple operators and subscribers in the unlicensed spectrum. In this case, the operators profit from operating on unlicensed resources while the users choose which unlicensed bands to transmit based on the interference penalty price. Additionally, the adopted game strategies make sure the interference to the WiFi access point be kept under a tolerable level.

\emph{Matching game} theory \cite{gale1962college,roth1992two} has been used for resource allocation in LTE-Unlicensed \cite{gu2015exploiting, gu2016lte}. Its aim is to find proper and stable unlicensed user partners for the cellular users. With the matching games, the competition and negotiation among distinct user sets of the LTE-Unlicensed and WiFi systems can be well modeled, where distributed solutions can be devised. In \cite{gu2015exploiting}, the interaction between LTE-Unlicensed and WiFi users is modeled by utilizing the the matching game-based student-project allocation. Preference lists for these two types of users are generated to avoid the interference between them, while the time division multiple access (TDMA) method is utilized to avoid the interference among the co-channel LTE-Unlicensed users. However, \cite{gu2015exploiting} does not consider power control to mitigate interference at unlicensed users. In \cite{teng2017sharing} a dynamic spectrum sharing solution among multiple operators in the unlicensed spectrum with time-varying traffic was proposed. Similarly, in \cite{gu2017dynamic} the matching theory framework was employed to solve the dynamic resource allocation problem for the LTE-Unlicensed. Apart from the distinguished formulated optimization problem, our matching-based solution is also different from the studies in \cite{teng2017sharing, gu2017dynamic}, in which a sequence of the one-to-one matching game is utilized to combine with the Lagrangian relaxation-based solution \cite{7590070, boyd2009convex} for finding decisions on unlicensed subchannels and transmit power.

\indent The above mentioned works and other existing works on LTE-Unlicensed do not consider the important issue of \emph{backhaul protection}, which should be rigorously dissected in dense small cell deployment situations with different backhaul solutions, e.g., non-line-of-sight (NLOS) microwave, wireless mesh networks, and xDSL \cite{baldemair2015ultra}. Note that many current applications require large amount of upload capacity such as Internet of Things (IoTs), virtual office, Mobile Edge Computing (MEC), web meeting, and connected vehicle safety applications \cite{Ciscorp1, Ericssonrep2}. It is augured that the backhaul network will be a major performance bottleneck in small cell networks \cite{ghimire2015revisiting}.


\indent Furthermore, to adapt the inevitable traffic explosion, it is necessary to enhance the \emph{uplink} data rate in the future mobile networks \cite{oueis2016uplink}. This is a direct result of communication scenarios with significant uplink traffic loads such as the integration of cloud-enabled technologies, the proliferation of IoT systems, machine-to-machine, and machine-to-cloud platforms in wireless networks. To guarantee the service demands of the LTE-Unlicensed users, it is necessary to consider uplink communications \cite{Haijun_join_c_p_2015, liu2016user}. 
}
\subsection{Research Contributions}		

{\color{gray}To the best of our knowledge, this is the first work to investigate the mobile blockchain with dynamic resource management using LTE-Unlicensed technology. The main contributions of this work are summarized as follows.

\indent This paper develops an orchestration scheme of channel and transmit power for the \emph{uplink} of an LTE-Unlicensed system to enable coexistence with a WiFi system. In particular, interference threshold protection for the WiFi system is studied. The chunk-based channel allocation approach (i.e., subcarrier aggregation) is used to allocate the unlicensed spectrum for the uplink transmissions in an orthogonal frequency division multiple access (OFDMA)-based system \cite{zhu2009chunk}. To obtain a suboptimal solution, we develop distributed algorithms based on the Lagrangian relaxation approach. In addition, we take the competitive behavior of selfish and rational network entities into consideration by modeling the problem as a matching game  \cite{gale1962college,roth1992two}. Our key research contributions are summarized as follows.

\begin{itemize}
	
	\item We formulate an optimization problem of channel and power allocations for the uplink LTE-Unlicensed. The goal is to maximize the overall network utility while guaranteeing WiFi access point's interference limit, protecting limited backhaul capacity links, and meeting the data rate requirements of the served small cell users.
	
	\item To solve the formulated NP-hard problem, we employ Lagrangian relaxation to decompose it into tractable subproblems that separate the power allocation and the channel assignment. An analytical framework is developed to find a locally optimal solution for channel and power allocations. Two low-complexity solutions are further devised by combining Lagrangian relaxation with the matching game. In the proposed designs, small cell users compete to get matched with the chunk-based channels in the formulated one-to-one matching game. After that, we develop distributed algorithms that decide the assignment of channel and the power allocation for small cell users in a distributed manner. We demonstrate that the proposed algorithms converge to the suboptimal solutions with low computational complexity.
	
	\item Simulation results with practical parameters confirm that the proposed approach gives suboptimal solutions and it only takes a small number of iterations to converge. 
\end{itemize}


\indent The remainder of this paper is organized as follows. In Section \ref{model}, we describe the system model of the coexistence of LTE-Unlicensed and WiFi systems, and the problem formulation. The formulated problem solving based on the Lagrangian relaxation method is presented in Section \ref{o_3}. Two suboptimal solutions by combining Lagrangian relaxation with one-to-one matching game are devised in Section \ref{ss_3}. The computational complexity of the designed algorithms are analyzed in Section \ref{complexity_s}. Section \ref{simul} gives simulation results to verify the effectiveness of the suggested algorithms. Concluding remarks for the whole paper are given in Section \ref{conclusion}.
}
\section{Network model and problem definition}
\subsection{Network model}

\begin{figure}[h!] 
	\centering
	\includegraphics[width=3.5 in]{System_model}  \\
	\centering
	\caption{LTE-Unlicensed system architecture}  \label{fig:01}
\end{figure}

We consider an uplink transmission of a small cell network as shown in Figure \ref{fig:01}. In this model, a set $\mathcal{M}$ of small cell base stations are deployed to serve a set $\mathcal{N}$ of SUEs. These SBSs and SUEs are employed to operate on both licensed and unlicensed channels. For utilizing a set $\mathcal{K}$ of unlicensed channels, the LTE standard is employed in the SBS whenever the unlicensed channel is scheduled for the SBS. It is assumed that $K$ unlicensed channels are orthogonally and correspondingly to occupancy of $K$ WiFi access points, i.e., unlicensed channel $k \in \mathcal{K}$ is being used by AP $k$. Each AP $k$ serves a set of $\mathcal{N}_k$ WiFi stations. Moreover, it is also assumed that existing a network controller that can observe network state $S(\tau)$ at the beginning of each slot $\tau$ before making a transmission decision for allocating unlicensed channels to the SBSs. The network is described by a collection of queue backlogs. Every slot $\tau$, a control action is taken, and this action affects arrivals and departures of the queues and also creates a collection of real valued attribute vectors. 

\subsection{Mobile Blockchain}
{\color{gray}
Blockchain can be employed for mobile applications to support peer-to-peer (P2P) secure data services. To create a chain of blocks, the mining needs to be done. The mining process is used to confirm and secure transactions to be stored in a block. This mining process is organized as a speed game among the miners with different computing powers. The problem is expensive to solve and takes high computing power, time, and energy. In brief, this proof-of-work puzzle includes considering a set of transactions that are present in the network, solving a mathematical problem that depends on this set and propagating the results to the blockchain network for this solution to be checked and reach consensus. Once all these steps are done successfully, the set of transactions proposed by the miner forms a block that is appended to the current blockchain.  
}

\subsubsection{Chain Mining with Edge Computing}
{\color{gray}
We consider a mobile blockchain application, e.g., as presetned in [29]. There is a group of N mobile users, i.e, the miners, the set of which is denoted by $\mathcal{N} = \{1,2,...,N\}$. Each mobile user runs mobile blockchain applications to record the transactions performed in the group. There is an Edge computing Service Provider (ESP) deploying the edge computing units/nodes for the miners. The aforementioned proof-of-work puzzle can be offloaded to a nearby  edge computing unit. In particular, the edge computing units offer computing resources to mobile users. Note that we assume the link between the mobile nodes and edge computing units are always secured which can be achieved by some security solutions. 

\indent ESP, i.e., the seller, sells the edge computing services, and the miner, i.e., the buyers, access and consume this service from the nearby edge computing unit. Each miner $i \in \mathcal{N}$ determines their individual service demand, denoted by $x_i$ 

}


\subsection{Problem formulation}
\subsubsection{WiFi's QoS Constraints}
At the beginning of each time slot, from the $k$th WiFi viewpoint, the $k$th band is assumed to be busy if the SBSs are being transmit data with an adverse interference to the $k$th WiFi system. The busy probability of unlicensed channel $k$ due to the SBSs' utilization is calculated as
%\begin{equation}
%\theta_{k}^{\mathsf{busy}} = 1 - \prod_{m \in \mathcal{M}_{k}^I} (1-\theta_{mk}^{\mathsf{act}}),~\forall k
%\end{equation}
\begin{equation}
\theta_{k}^{\mathsf{busy}} = 1 - \sum_{m \in \mathcal{M}_{k}^I} \theta_{mk}^{\mathsf{act}},~\forall k
\end{equation}
where $\mathcal{M}_{k}^I = \cup_m\{\text{SBS}~m:~\sum_{l=l_k}^{l_{k+1}-1}I_{km}^l \ge I_{k}^{\text{th}}\}$, $\theta_{mk}^{\mathsf{act}}$ is the active probability of the SBS $m$ on unlicensed channel $k$. We note that the interference level at the APs from SBSs is determined via IEIC method [ref to here]. 

\indent According to analysis in [23], the stationary probability, $p_k^{\mathsf{trans}}$, that WiFi stations transmit a packet on unlicensed channel $k$ can be written as 
\begin{equation} \label{eq:02}
p_{k,\mathsf{W}}^{\mathsf{trans}} = {\frac{{2(1 - 2p_{k, \mathsf{W}}^{\mathsf{col}})}}{(1 - 2p_{k, \mathsf{W}}^{\mathsf{col}})(W_{k}+1) + p_{k, \mathsf{W}}^{\mathsf{col}}W_{k}(1-(2p_{k, \mathsf{W}}^{\mathsf{col}})^{X_{k}})},}
\end{equation}
where $W_{k}$ is the minimum backoff window size, $X_{k}$ is the maximum contention stage, $p_{k, \mathsf{W}}^{\mathsf{col}}$  is the collision probability, which is given by 
\begin{equation} \label{eq:03}
p_{k, \mathsf{W}}^{\mathsf{col}} = 1-(1-p_k^{\mathsf{trans}} )^{N_k-1}(1-\theta_{k,\mathsf{S}}^{\mathsf{trans}}).
\end{equation}
in which the transmission probability of the small cell network is determined as $\theta_{k,\mathsf{S}}^{\mathsf{trans}} = \sum_{m \in \mathcal{M}_{k}^I} \theta_{mk}^{\mathsf{act}}$. This one is the probability that the SBSs is scheduled on the unlicensed channel $k$.  

\indent We note that, in \eqref{eq:03}, the second term denote the probability that a WiFi station transmission does not collide with any other WiFi stations and LTE-Unlicensed system, i.e., all the other WiFi stations do not transmit any packet and it will not collide with the SBSs. From \eqref{eq:02} and \eqref{eq:03}, given $\theta_{k,\mathsf{S}}^{\mathsf{trans}}$, $p_{k, \mathsf{W}}^{\mathsf{col}}$ and $\tau_k$ can be found via a numerical method. Here, $\theta_{k,\mathsf{S}}^{\mathsf{trans}}$ is also active probability on the channel $k$. 

\indent Since duration of one LTE frame is $10 ms$, and is much larger than the WiFi time slot (in the order of $\mu s$), the time fraction occupied by the LTE-Unlicensed on unlicensed channel $k$, represented as $\theta_{k,\mathsf{S}}^{\mathsf{trans}}$. Due to the LTE-Unlicensed is deployed based on Listen Before Talk (LBT) algorithm, the LTE-Unlicensed has to sense a channel that is occupying by the WiFi AP. The SBS can be scheduled on a channel if and only if this channel is sensed being idle from WiFi system at the beginning each time slot $\tau$. Thus, from the LTE-Unlicensed system perspective, the idle channel probability is equivalent to $p_k^{\mathsf{idle}}= (1-p_k^{\mathsf{trans}} )^{N_k}$, in each backoff state of the slot $\tau$. The collision to the WiFi $k$ occurs only when its WiFi stations starts data transmission while its channel is being interfered by SBSs. To guarantee the WiFi' QoS, the collision probability at the WiFi station that is caused by the SBSs must be below the tolerable and preset threshold $p_{k, \mathsf{W}}^{{\mathsf{col,max}} }$, as follow
\begin{equation} \label{eq:04}
p_{k, \mathsf{W}}^{\mathsf{col}}  \leq p_{k, \mathsf{W}}^{{\mathsf{col,max}} }, ~\forall k.
\end{equation}

\indent On the other hand, in order to guarantee collision probability at the WiFi station, the channel access probability for each channel $k$ should be designed that less than or equal to a predefined threshold as
\begin{equation} \label{eq:05}
\theta_{k,\mathsf{S}}^{\mathsf{trans}} \leq 1- \frac{1- p_{k, \mathsf{W}}^{\mathsf{col}}}{(1-p_k^{\mathsf{trans}} )^{N_k-1}}, ~\forall k \in \mathcal{K}.
\end{equation}

In \eqref{eq:04}, we note that the $\theta_{k,\mathsf{S}}^{\mathsf{trans}}$ parameter is then scheduled to SBSs by an unlicensed channel scheduler that is deployed for the LTE-Unlicensed.  

\subsubsection{Unlicensed Channel Scheduler Analysis} It is assumed that exist a channel scheduler to allocate unlicensed channel to the SBSs at each time slot $\tau$. Let denoting the binary variable $\omega_{mk}(\tau) = \{0,1\}$ as the unlicensed channel selection $k$ from the SBS $m$ at the time slot $\tau$. In this channel scheduler, each SBS is only scheduled to at most one unlicensed channel, meanwhile each unlicensed channel is only assigned to at most one SBS at time slot $\tau$. Thus, by considering the time scheduler in a long time, the time average for activating on the unlicensed channel $k$ of the SBS $m$ is defined as 
\begin{equation}
\overline{\omega}_{mk} = \lim_{t\rightarrow \infty} \dfrac{1}{t} \sum_{\tau=0}^{t-1} {\omega}_{mk}(\tau),~ \forall m,k
\end{equation}
Hence, the activated time average on unlicensed channel $k$ is 
\begin{equation}
\overline{\omega}_{k,\mathsf{S}}^{\mathsf{act}}  = \sum_{m \in \mathcal{M}}\overline{\omega}_{mk},~ \forall k.
\end{equation}
\indent Since we consider in a long-time, we can consider the fraction of time $\theta_{mk}^{\mathsf{act}}$ and $\theta_{k,\mathsf{S}}^{\mathsf{trans}}$ for the SBS $k$ and the LTE-Unlicensed on the channel $k$ as $\overline{\omega}_{mk}$ and $\overline{\omega}_{k,\mathsf{S}}^{\mathsf{act}}$, respectively. 

%
%
%\indent Due to the LTE-Unlicensed is deployed based on Listen Before Talk (LBT) algorithm, the LTE-Unlicensed has to sense a channel that is occupying by the WiFi AP. The SBS can be scheduled on a channel if and only if this channel is sensed being idle from WiFi system at the beginning each time slot $\tau$. Hence, the probability the SBS $m$ active on the unlicensed channel $k$ is formulated as 
%
%\begin{equation}
%\theta_{\mathsf{mk}}^{k,\mathsf{act}}  = (1-p_k^{\mathsf{trans}} )^{N_k}  \prod_{m' \neq m} \theta_{m'k}^{\mathsf{act}},~ \forall k
%\end{equation}


%
%

%\textbf{Remark-1}: Accordingly, when the window side, $W_{S}$, is adopted in the SBSs, the access probability to unlicensed channel $k$ is given by 
%\begin{equation} \label{eq_23}
%p_{\mathsf{S}}^{k,\mathsf{trans}} = {\frac{{2(1 - 2p_{\mathsf{S}}^{k,\mathsf{col}})}}{(1 - 2p_{\mathsf{S}}^{k,\mathsf{col}})(W_{\mathsf{S}}+1) + p_{\mathsf{S}}^{k,\mathsf{col}}W_{\mathsf{S}}(1-(2p_{\mathsf{S}}^{k,\mathsf{col}})^{M_{\mathsf{S}}})},}
%\end{equation}
%where $p_m^{k,\mathsf{col}}$ is the collision probability experienced by the SBSs on unlicensed channel $k$, which can be written as 
%\begin{eqnarray}
%p_{\mathsf{S}}^{k,\mathsf{col}} = 1 - (1-p_k^{\mathsf{trans}} )^{N_k}, \forall k \in \mathcal{K}
%\end{eqnarray}

\subsubsection{Data transmission model for the uplink transmission}
When the SUE have data in its backlog, it transmits its data given the allocated network resources. By using carrier aggregation (CA) technique, each SUE can simultaneously transmitting data on both licensed and unlicensed channels to transmit its data. Hence, the data rate of the SUE $n\in \mathcal{N}_m$ at each time slot $\tau$ can be determined as follows: 
\begin{equation}
R_{nm}(\tau) = R_{nm}^{\mathsf{L}}(\tau)+ R_{nm}^{\mathsf{U}}(\tau),
\end{equation}
where the data transmission rate on the licensed channel is assumed to be fixed value $R_{nm}^{\mathsf{L}}(\tau)$ that is maintained on the licensed channel. Meanwhile, the data rate of the SUE on the unlicensed channel that is determined as 
\begin{equation}
R_{nm}^{\mathsf{U}}(\tau) = \sum_{k \in \mathcal{K}} \omega_{mk}(\tau) p_k^{\mathsf{idle}} \alpha_{nm}^{k}(\tau)r_{mn}^k(\tau), 
\end{equation}
where $r_{mn}^k(\tau)$ is the expected data rate provided by an resource block in packets per frame which depends on the condition of channel $k$ between the SBS $m$ and SUE $n\in \mathcal{N}_m$ at each time slot $\tau$;



Besides, by denoting $\overline{R}_{nm}^{\mathsf{U}}$ and $\overline{R}_{nm}^{\mathsf{L}}$ as the time average data rate of the SUE $n\in \mathcal{N}_m$ on unlicensed channel and licensed channel, respectively. We have [ref]: 
\begin{equation}
\overline{R}_{nm}^{\mathsf{U}} =   \lim_{t\rightarrow \infty} \dfrac{1}{t} \sum_{\tau=0}^{t-1}R_{nm}^{\mathsf{U}}(\tau), \forall m\in \mathcal{M}, n \in \mathcal{N}_m.
\end{equation}
\begin{equation}
\overline{R}_{nm}^{\mathsf{L}} =   \lim_{t\rightarrow \infty} \dfrac{1}{t} \sum_{\tau=0}^{t-1}R_{nm}^{\mathsf{L}}(\tau), \forall m\in \mathcal{M}, n \in \mathcal{N}_m.
\end{equation}
Thus, the time average data rate of each SUE $n \in \mathcal{N}_m$ is 
\begin{equation}
\overline{R}_{nm} = \overline{R}_{nm}^{\mathsf{U}} + \overline{R}_{nm}^{\mathsf{L}}.
\end{equation}



\subsection{Backhaul link constraint analysis}

Depending on various backhaul link type (i.e., this backhaul link using self-backhaul based on decode and forward mechanism), data rate forwarding via this backhaul is different at each time slot $\tau$. Hence, by considering the backhaul link capacity at SBS $m$ are constrained by $R_{m}^{\mathsf{bh}}(\tau)$, to avoid congestion and delay at the backhaul links of the SBSs, the following constraint has to guaranteed: 
\begin{equation}
\sum_{n\in \mathcal{N}_m}R_{nm}(\tau) \leq  R_{m}^{\mathsf{bh}}(\tau),~\forall m \in \mathcal{M}.
\end{equation}

Depending on various backhaul link type (i.e., this backhaul link using self-backhaul based on decode and forward mechanism), data rate forwarding via this backhaul is different at each time slot $\tau$. Hence, by considering the backhaul link capacity at SBS $m$ are constrained by $R_{m}^{\mathsf{bh}}(\tau)$, to avoid congestion and delay at the backhaul links of the SBSs, the following constraint has to guaranteed: 
\begin{equation}
\sum_{n\in \mathcal{N}_m}R_{nm}(\tau) \leq  R_{m}^{\mathsf{bh}}(\tau),~\forall m \in \mathcal{M}.
\end{equation}


\subsection{Utility function}
We assume that each SUE maintains a traffic queue to buffer the arriving packets. Beside, these SUEs alway have data packets in theirs buffer to offload data to the server. Each SUE experiences the amount of its satisfaction following the time average data rate $\overline{R}_{mn}$. Moreover, we are interested in allocating resources to elastic source. Each SUE $n \in \mathcal{N}_m$ derives a utility $U_{nm}(\overline{R}_{nm})$ when it transmit at time average rate $\overline{R}_{nm}$. The value $U_{nm}(\overline{R}_{nm} )$ represents the \emph{utility} associated with SUE $n\in \mathcal{N}_m$ when uses the unlicensed channel of WiFi $k$ to transmit at time average rate $\overline{R}_{nm}$. The functions $U_{nm}(\overline{R}_{nm})$ are assumed to be concave, continuous, and non-decreasing over the interval ${R}_{mn}\geq0$. They are not required to be differentiable. For example, we can choose $U_{nm}(\overline{R}_{mn})=\log(\overline{R}_{nm})$ for each $k\in \mathcal{K}$, which leads to the well known \emph{proportional fairness utility} \cite{9}. 

\subsection{Optimization problem}
\indent From the above analysis, the optimization problem for the coexistence of WiFi and LTE-Unlicensed systems can be formulated as follows: 

 $(\textbf{OP}\text{-}1)$: \vspace*{-1.5mm}	
\begin{align}
&\text{Maximize:} \ \ \ \ \ \ \ \ \sum_{m\in\mathcal{M}} \sum_{n\in\mathcal{N}_m} U_{nm}(\overline{R}_{nm}) \label{eq_16} \\
&\text{Subject to:} \notag \\
& \ \ \ \ \ \ \ \ \ \ \sum_{n\in \mathcal{N}_m} {R}_{nm}(\tau) \leq R_{m}^{\mathsf{bh}}(\tau),~\forall m \in \mathcal{M}, \forall \tau \label{eq_18}\\
& \ \ \ \ \ \ \ \ \ \ \theta_{k,\mathsf{S}}^{\mathsf{trans}} \leq 1- \frac{1- p_{k, \mathsf{W}}^{\mathsf{col}}}{(1-p_k^{\mathsf{trans}} )^{N_k-1}},~ \forall k \in \mathcal{K}, \label{eq_19}\\
& \ \ \ \ \ \ \ \ \ \ \sum_{k\in\mathcal{K}}\omega_{mk}(\tau) \leq 1, \forall m \in \mathcal{M},~\forall \tau \label{eq_20}\\
& \ \ \ \ \ \ \ \ \ \  \sum_{m\in\mathcal{M}}\omega_{mk}(\tau) \leq 1,~ \forall k \in \mathcal{K},~\forall \tau \label{eq_21}\\
& \ \ \ \ \ \ \ \ \ \  \sum_{n\in\mathcal{N}_m}\alpha_{nm}^{k}(\tau) \leq 1,~ \forall k \in \mathcal{K},~\forall m \in \mathcal{M}, ~\forall \tau \label{eq_22}\\
& \ \ \ \ \ \ \ \ \ \ \omega_{mk}(\tau) = \{0,1\},~\alpha_{nm}^{k}(\tau) \in [0,1],~\forall \tau . \label{eq_23}
\end{align}

\indent In the $(\textbf{OP}\text{-}1)$, the constraint \eqref{eq_18} guarantees the backhaul link capacity cannot exceed a predefined threshold. The constraint \eqref{eq_19} represents the QoS constraints of the WiFi APs'.  The constraint \eqref{eq_20} represents at most one SBS to be assigned to the unlicensed channel $k$  at each time $\tau$. The constraint \eqref{eq_21} guarantee at most one unlicensed channel to be allocated to one SBS at each time $\tau$. The constraint \eqref{eq_22} represents the total fraction of time of whole SUEs in the SBS have to less than one. \\

%\textit{\subsection{Queuing model to guarantee SUE QoS}
%Each SUE $n\in \mathcal{N}_m$ transmission has a queue whose length evolves according to 
%\begin{equation}
%Q_{nm}(\tau+1) = \max[0,Q_{nm}(\tau) - R_{nm}(\tau)] + \lambda_{nm}(\tau), 
%\end{equation}
%where $Q_{nm}(\tau), R_{nm}(\tau), \lambda_{nm}(\tau)$ stand for the queue backlog size at SUE $n \in \mathcal{N}_m$, the number of bits leaving the queue of the transmitter SUE $n$, and the number of bits added to the queue of the transmitter of SUE $n$, respectively. Note that, the arrival process $\lambda_{nm}(\tau) \in [\lambda_{nm}^{\mathsf{min}}, \lambda_{nm}^{\mathsf{max}}]$ is associated with the placement of packets of the offloaded application task}

\section{Lyapunov Optimization Theory-based Solution for the Coexistence of LTE-Unlicensed and WiFi Systems}
The optimization problem can be solved via the stochastic network optimization theory of \cite{9}. This problem involves a function of a time average. It does not conform to the structure required for the Lyapunov drift-plus-penalty framework in \cite{9}. We must transform the problem (2)-(5) to the problem involves only time average (not function of time average), so that the Lyapunov framework can be apply.\\
\indent \emph{Lemma 1:} (Equivalent Transformation) The problem \eqref{eq_16}- \eqref{eq_23} is equivalent to the following 
transformed problem:

\begin{align}
&\text{Maximize:} \ \ \ \ \ \ \ \ \sum_{m\in\mathcal{M}} \sum_{n\in\mathcal{N}_m} \overline{U}_{nm}({y}_{nm}) \\
&\text{Subject to:}  ~\eqref{eq_18}-~\eqref{eq_23} \notag \\
& \ \ \ \ \ \ \ \ \ \ \overline{y}_{nm} \leq \overline{x}_{nm},\ \ \  \forall n \in\mathcal{N}_m, m \in \mathcal{M}, \label{eq_25}\\
& \ \ \ \ \ \ \ \ \ \ 0 \leq y_{nm}(\tau) \leq x_{nm}^{\mathsf{max}}, \forall m \in \mathcal{M}, n \in \mathcal{N} \label{eq_26}.
\end{align}
where $y_{nm}(\tau)$ is auxiliary variables, and $\overline{U}_{nm}({y}_{nm})$ is defined as the time average of the process $U_{nm}({y}_{nm})(\tau)$. The auxiliary variable $y_{nm}(\tau)$ acts as proxies for the actual transmission rate variables $x_{nm}(\tau)$.\\
\indent \emph{Proof:} 


 
\subsection{Virtual Queues}
\indent To facilitate satisfaction of the constraint \eqref{eq_25}, for each $n \in\mathcal{N}_m$ define a \emph{virtual queue} $Q_{nm}(\tau)$ with dynamics:
\begin{equation} \label{eq_27}
{Q_{nm}}(\tau + 1) = \max [{Q_{nm}}(\tau) + {y_{nm}}(\tau) - {x_{nm}}(\tau),0].
\end{equation}
\indent The update \eqref{eq_27} can be interpreted as queueing equation where $y_{nm}(\tau)$ is the arrival data of SUE $n \in \mathcal{N}_m$ on slot $\tau$, and $x_{nm}(\tau)$ is the transmission data. Stabilizing $Q_{nm}(\tau)$ ensures $\overline{y}_{nm}\leq \overline{x}_{nm}$.\\
\indent To satisfy the constraints (8), for each $n \in\mathcal{N}_m$ define a \emph{virtual queue} $Z_{nm}(\tau)$ with dynamics:
\begin{equation}
{Z_{nm}}(\tau + 1) = \max [{Z_{nm}}(\tau) + {x_{nm}}(\tau) - R_{nm}(\tau),0].
\end{equation}
\indent The intuition is that ${x_k}(t)$ can be viewed as the ``arrivals" on slot $t$, and $R_{nm}(\tau)$ can be view as the ``offered service" on slot $t$. Stabilizing virtual queue $Z_k(t)$ ensures the time average of the ``arrivals" is less than or equal to the time average of the ``service", which ensure constraints \eqref{eq_25}.\\
\indent We define the collision queue $W_k(t)$ for each AP $k$ as follows \cite{3}
\begin{equation}
W_k(\tau + 1) = \max [W_k(\tau) - (1- \frac{1- p_{k, \mathsf{W}}^{\mathsf{col}}}{(1-p_k^{\mathsf{trans}} )^{N_k-1}}),0] + \xi_{k,\mathsf{S}}^{\mathsf{trans}}(\tau).
\end{equation}
where $\xi_{k,\mathsf{S}}^{\mathsf{trans}}$ is the collision variable for channel $k$ as defined in the previous section. Stabilizing collision queue $W_k(\tau)$ ensures constraint of collision maximum tolerance (10).

\subsection{The Drift-Plus-Penalty Algorithm}
Define the following quadratic function $L(t)$:
\begin{dmath}
L(\tau) \buildrel \Delta \over = {{1 \over 2}}\left[ \sum\limits_{m \in {\cal M}} \sum\limits_{n \in {\cal N}_m} Q_{nm}^2(\tau) + \sum\limits_{m \in {\cal M}} \sum\limits_{n \in {\cal N}_m} {Z_{nm}^2}(\tau) +  {\sum\limits_{m \in {\cal M}}{H_m}{{(t)}^2}} \right] 
\end{dmath}
\indent Intuitively, taking actions to push $L(t)$ down tends to maintain stability of all queues. Define $\Delta (t)$ as the drift on slot $t$:
\[\Delta(t) \buildrel\Delta\over =L(t+1)-L(t)\] \\
\indent Let $\bm{\Theta}(t)=(Q_k(t),Z_k(t),H_m(t))|_{k\in\mathcal{K},m\in\mathcal{M}}$ be the vector of all virtual queue values on slot $t$. The algorithm is designed to observe the queues and the current state of the channel on each slot $t$, and then choose $x_k(t)$ and $\gamma_k(t)$ subject to $0 \leq \gamma_k(t) \leq x_{k}^{max}$ to minimize a bound on the following \emph{drift-plus-penalty expression} \cite{9}:
\[\Delta(t)-V\sum_{k\in\mathcal{K}}U_{nm}(\gamma_k(t))\]
where $V$ is a non-negative weight that affects a performance bound. Intuitively, the value of $V$ affects the extent to which our control action on slot $t$ emphasized utility optimization in comparison to drift minimization.\\
\indent \emph{Lemma 2:} Under any control algorithm, we have:
\begin{dmath}
\Delta(t)-V\sum_{k\in\mathcal{K}}U_{nm}(\gamma_k(t))\leq B(t)- V\sum_{k\in\mathcal{K}}U_{nm}(\gamma_k(t)) + \sum_{k\in\mathcal{K}}Q_k(t)[\gamma_k(t)-x_k(t)] + \sum_{k\in\mathcal{K}}Z_k(t)[x_k(t)-\sum_{m\in\mathcal{M}}c_k\pi_m\omega_{km}(t)]+ \sum_{m\in\mathcal{M}}H_m(t)[C_m(t) - \rho_mc_m]
\end{dmath}
where $B(t)$ is defined:
\begin{align*}
B(t) & \buildrel \Delta \over = {1\over 2}\sum_{k\in\mathcal{K}}[\gamma_k(t)-x_k(t)]^2 \\
& + {1\over 2}\sum_{k\in\mathcal{K}}[x_k(t)-\sum_{k\in\mathcal{K}}c_k\pi_m\omega_{km}(t)]^2 \\
& + {1\over 2}\sum_{m\in\mathcal{M}}[C_m(t) - \rho_mc_m]^2
\end{align*}
\indent \emph{Proof:} Squaring (12) and using $max[y,0]^2 \leq y^2$ for any real number $y$ yields:
\begin{align*}
Q_k(t+1)^2 & \leq Q_k(t)^2 + (\gamma_k(t) - x_k(t))^2\\
& + 2Q_k(t)[\gamma_k(t) - x_k(t)]
\end{align*}
Similarly, squaring (13) gives:
\begin{align*}
Z_k(t+1)^2 & \leq Z_k(t)^2 + (x_k(t) - \sum_{m\in\mathcal{M}}c_k\pi_m\omega_{km}(t))^2\\
& + 2Z_k(t)[x_k(t) - \sum_{m\in\mathcal{M}}c_k\pi_m\omega_{km}(t)]
\end{align*}
and, squaring (14) gives:
\begin{align*}
H(t+1)^2 & \leq H(t)^2 + (C_m(t) - \rho_mc_m)^2\\
& + 2H(t)[C_m(t) - \rho_mc_m]
\end{align*}
Summing over $k\in\mathcal{K}$, $m\in\mathcal{M}$ and dividing by 2 yields the result.\hfill $\square$\\
\indent The value of $B(t)$ can be upper bounded by a finite constant $B$ every slot, where $B$ depends on the maximum possible values that $x_k(t)$ and $\gamma_k(t)$ can take.\\
\indent The algorithm is derived by identifying the factors that involve decision variables $\gamma_k(t)$, $x_k(t)$ and $\omega_k(t)$ in the last four terms. Isolating the $\gamma_k(t)$ variables in the last four terms on the right hand side of (15) give the expression:
\begin{equation}
\sum_{k\in\mathcal{K}}[-VU_{nm}(\gamma_k(t)) + Q_k(t)\gamma_k(t)]
\end{equation}
Similarly, isolating the $x_k(t)$ variables in the last four terms on the right-hand-side of (15) give the expression:
\begin{equation}
\sum_{k\in\mathcal{K}}[-Q_k(t)x_k(t) + Z_k(t)x_k(t)]
\end{equation}
and isolating the $\omega_{km}(t)$ variables give the expression:
\begin{equation}
\sum_{k\in\mathcal{K}}Z_k(t)\sum_{m\in\mathcal{M}}c_k\pi_m\omega_{km}(t)- \\
\sum_{m\in\mathcal{M}}H_m(t)\sum_{k\in\mathcal{K}}c_m\omega_{km}(t)(1-\pi_m)
\end{equation}
\indent The algorithm below is defined by observing the queues states and channel state $S_m(t)$ every slot $t$, and choosing actions to minimize the last four terms on the right-hand-side of (15) (not including the first term $B(t)$), given these observed quantities. Using definitions of $C_m(t)$ in (1) leads to the following on each slot $t$:
\begin{itemize}
  \item (Auxiliary Variables) Every slot $t$, each SU $k\in\mathcal{K}$ observes $Q_k(t)$ and  chooses $\gamma_k(t)$ as the solution to:\\
\begin{equation}
\begin{aligned}
& {\text{Maximize}}
& & VU_{nm}(\gamma_k(t)) - Q_k(t)\gamma_k(t) \\
& \text{Subject to}
& & 0 \leq \gamma_k(t) \leq x_{k}^{max}
\end{aligned}
\end{equation}
%  Maximize: \ \ \ $VU_{nm}(\gamma_k(t)) - Q_k(t)\gamma_k(t)$\\
%  Subject to: \ \ \ $0 \leq \gamma_k(t) \leq x_{k}^{max}$
  \item (Flow Control) Every slot $t$, each SU $k\in\mathcal{K}$ observes $Q_k(t)$ and $Z_k(t)$ and choose $x_k(t)$ to maximize:\\
\begin{equation}
\begin{aligned}
& {\text{Maximize}}
& & (Q_k(t)-Z_k(t))x_k(t) \\
& \text{Subject to}
& & x_k(t) \leq x_{k}^{max}
\end{aligned}
\end{equation}  
  \item (Scheduling) The SBS observes all queues $(\boldsymbol{Q}(t),\boldsymbol{Z}(t),\boldsymbol{H}(t))$ and channel state $S(t)$ on slot $t$, and chooses vector $\boldsymbol{\omega}(t)$ to maximize:\\
\begin{equation}
\begin{aligned}
& {\text{Maximize}}
& & \sum_{k\in\mathcal{K}}Z_k(t)\sum_{m\in\mathcal{M}}c_k\pi_m\omega_{km}(t)\\
& & & - \sum_{m\in\mathcal{M}}H_m(t)\sum_{k\in\mathcal{K}}c_m\omega_{km}(t)(1-\pi_m) \\
& \text{Subject to}
& & \sum_{k\in\mathcal{K}}\omega_{km}(t) \leq 1,\sum_{m\in\mathcal{M}}\omega_{km}(t) \leq 1
\end{aligned}
\end{equation}  
%  Maximize: $\sum_{k\in\mathcal{K}}Z_k(t)c_k\pi_{idle}\omega_k(t)-H(t)[\sum_{k\in\mathcal{K}}c_k\omega_k(t)(1-S(t))-\rho_{PU}]$\\
%  Subject to: $\sum_{k\in\mathcal{K}}\omega_k(t) = 1$
\item (Queue updates) Update virtual queues $Q_k(t)$, $Z_k(t)$ and $H_m(t)$ for all $k\in\mathcal{K}$ via (12), (13) and (14). 
\end{itemize}
\subsection{Example Utility Functions}
Suppose we have the following strictly concave utility functions for all $k\in\mathcal{K}$:
\begin{equation}
 U_{nm}(x_k)=ln(1+\nu_kx_k).
\end{equation}
Then the Auxiliary Variables decisions are:
\begin{equation}
{\gamma _k}(t) = \left[ {\frac{V}{{{Q_k}(t)}} - \frac{1}{{{\nu _k}}}} \right]_0^{x_k^{\max }},
\end{equation}
where the operation $[y]_{0}^{b}$ is equal to $y$ if $0\leq y \leq b$, 0 if $y<0$, and $b$ if $y>b$. These utility functions can be viewed as an accurate approximation of the proportionally fair utility function if we use $\nu_k = \nu$ for all $k$, for a large value of $\nu$. Alternatively, using the proportionally fair utilities function $U_{nm}(x_k)=ln(x_k)$ for all $k\in\mathcal{K}$ leads to $\gamma_k(t)=[V/Q_k(t)]_0^{x_k^{\max}}$, which indeed the same as (22) in the limit as $\nu_k \to \infty$.
\section{Algorithm performance}
The algorithm fits into the stochastic network optimization framework of \cite{9}, and hence it satisfies all desired constraints of the original problem (2)-(5) (as well as the transformed problem (6)-(11)), with an overall utility value that differs from the optimal $U^*$ by at most $O(1/V)$, which can be made arbitrarily small as the parameter $V$ is increased [3]. However, the $V$ parameter directly affects the size of the virtual queues, which affects convergence time of the algorithm to this utility [3]. Here we show that if the utility functions and network transmission sets have additional structure, the virtual queues $Q_k(t)$ and $Z_k(t)$ can be deterministically bounded for all time by constant that is proportional to $V$. Proofs are omitted due to page length restrictions (see \cite{9},\cite{12},\cite{14},\cite{15} for similar proofs).
\subsection{Bound on Data Queues $Q_k(t)$}
Suppose each utility function $U_{nm}(t)$ has right-derivatives that are bounded by a finite constant $\nu_k>0$ over the interval $0\leq x_k \leq x_{k}^{max}$. For example, this holds for the utility functions (22), with the $\nu_k$ parameters specified there indeed being the maximum right derivatives. Alternatively, if $U_{nm}(x)=min[x,\theta_k]$, then $\nu_k=1$.\\
\indent \emph{Lemma 3:} If utility function $U_{nm}(x)$ has maximum right derivative $\nu_k>0$, then:
\[0\leq Q_k(t) \leq Q_{max} = V\nu_k + x_{k}^{max}\ \ \ \forall t \in  \lbrace 0,1,2,... \rbrace\]
provide that this inequality hold for $Q_k(0)$.

\subsection{Bound on Capacity Queues $Z_k(t)$}
\indent \emph{Lemma 4:} For all $\forall k \in  \mathcal{K}$ we have:
\[0\leq Z_k(t) \leq V\nu^{max} + Kx^{max}\ \ \ \forall t \in  \lbrace 0,1,2,... \rbrace\]
provide that this inequality hold for $Z_k(0)$, and where $\nu^{max}$ and $x^{max}$ are defined as the maximum of all $\nu_k$, $x_k^{max}$ values: 
\[{\nu ^{max }} \buildrel \Delta \over = \mathop {\max }\limits_{k \in \mathcal{K}} {\nu _k},\ \ \ {x ^{max }} \buildrel \Delta \over = \mathop {\max }\limits_{k \in \mathcal{K}} {x_k^{max}}\]

\subsection{Bound on Collision Queues $H(t)$}
\indent \emph{Lemma 5:} For all $\forall m \in  \mathcal{M}$, such that $\pi_m \neq 1$, let $\epsilon > 0$ be such that $\pi_m \leq 1 - \epsilon$. Then, the worst case collision queue backlog for all channels $m$ is upper bounded by a finite constant $H_{max}$:
\[H_m(t) \leq H_{max} \buildrel \Delta \over = Q_{max}\frac{{(1-\epsilon)}}{\epsilon} + 1 \]


\section{Simulation}
We consider the network of 5 SUs opportunistically accessing to 9 orthogonal channels serving 9 PUs. Link capacities of all SUs and PUs are chosen randomly, from a uniform distribution on $[0,1]$. We choose the utility function of SUs $U_m(x_m) = ln(1 + \nu_kx_m)$. The QoS constraint $\rho_m$ is set to 0.2 for all channels. The Hungarian algorithm \cite{14} is used to solve (21). In order to show that our algorithm can adapt to the change of traffic statistics, we consider two cases: high and low channel-occupancy of PUs, where the channel-idle probability $\boldsymbol{\pi}$ is assumed to have a uniform distribution on $[0.1,0.3]$ and $[0.7,0.9]$ respectively.\\
\begin{figure}[h!]
\centering
\includegraphics[width=3.5 in]{RateAvg}  \\
\centering
\caption{The SU selection and channel allocation of the PU}
\end{figure}
\indent At the beginning, we assume that the network is under high channel-occupancy condition. Fig.2 represents the resulting average throughput of 5 SUs, using $V=10$, $x_k^{max} = 1$. After 250-th timeslot, the network state changes to the low channel-occupancy condition leading to the increase of SUs throughput. Fig.3 shows that the average values of $Q_k(t)$ and $Z_k(t)$ never exceeds 10 packets for any SUs $k$ (recall that the worst-case guarantee from Lemma 3 is $Q_k(t) \leq V\nu_k + x_k^{max} = 11$), and Lemma 4.\\
\indent Fig.4 illustrate the collision queue backlog versus time. This fig shows that the convergence of collision queue backlog ensures the worst-case from Lemma 5. Fig. 4 shows the average values of $Q_k(t)$ and $Z_k(t)$ versus values of V. This fig shows that the values of $Q_k(t)$ and $Z_k(t)$ always ensure Lemma 3 and Lemma 4.
% An example of a floating figure using the graphicx package.
% Note that \label must occur AFTER (or within) \caption.
% For figures, \caption should occur after the \includegraphics.
% Note that IEEEtran v1.7 and later has special internal code that
% is designed to preserve the operation of \label within \caption
% even when the captionsoff option is in effect. However, because
% of issues like this, it may be the safest practice to put all your
% \label just after \caption rather than within \caption{}.
%
% Reminder: the "draftcls" or "draftclsnofoot", not "draft", class
% option should be used if it is desired that the figures are to be
% displayed while in draft mode.
%
%\begin{figure}[h!]
%\label{fig_sim2}
%\centering
%\includegraphics[width=3.5 in]{AvgBacklog}  \\
%\centering
%\caption{The SU selection and channel allocation of the PU}
%\end{figure}
\begin{figure}[h!]
\centering
\includegraphics[width=3.5 in]{AvgBacklog}  \\
\centering
\caption{The SU selection and channel allocation of the PU}
\end{figure}



%\begin{figure}[!t]
%\centering
%\includegraphics[width=0.4\textwidth]{AvgBacklog.eps}
% where an .eps filename suffix will be assumed under latex, 
% and a .pdf suffix will be assumed for pdflatex; or what has been declared
% via \DeclareGraphicsExtensions.
%\caption{ The convergence of average backlog versus time.}
%\label{fig_sim2}
%\end{figure}


%\begin{figure}[h!]
%\centering
%\includegraphics[width=3.5 in]{CollisionBacklog}  \\
%\centering
%\caption{The SU selection and channel allocation of the PU}
%\end{figure}
%\begin{figure}[!t]
%\centering
%\includegraphics[width=0.4\textwidth]{CollisionBacklog}
%\caption{ The convergence of collision backlog versus time.}
%\label{fig_sim3}
%\end{figure}

\begin{figure}[h!]
\centering
\includegraphics[width=3.5 in]{BacklogVsV}  \\
\centering
\caption{The SU selection and channel allocation of the PU}
\end{figure}

%\begin{figure}[!t]
%\centering
%\includegraphics[width=0.4\textwidth]{BacklogVsV}
% where an .eps filename suffix will be assumed under latex, 
% and a .pdf suffix will be assumed for pdflatex; or what has been declared
% via \DeclareGraphicsExtensions.
%\caption{ Average queues backlog vs. V.}
%\label{fig_sim4}
%\end{figure}
%\begin{figure}[h!]
%\centering
%\includegraphics[width=0.65\textwidth,natwidth=610,natheight=642]{CogFem.jpg}  \\
%\centering
%\caption{secondary network model }
%\label{fig_model}
%\end{figure}
% Note that IEEE typically puts floats only at the top, even when this
% results in a large percentage of a column being occupied by floats.


% An example of a double column floating figure using two subfigures.
% (The subfig.sty package must be loaded for this to work.)
% The subfigure \label commands are set within each subfloat command, the
% \label for the overall figure must come after \caption.
% \hfil must be used as a separator to get equal spacing.
% The subfigure.sty package works much the same way, except \subfigure is
% used instead of \subfloat.
%
%\begin{figure*}[!t]
%\centerline{\subfloat[Case I]\includegraphics[width=2.5in]{subfigcase1}%
%\label{fig_first_case}}
%\hfil
%\subfloat[Case II]{\includegraphics[width=2.5in]{subfigcase2}%
%\label{fig_second_case}}}
%\caption{Simulation results}
%\label{fig_sim}
%\end{figure*}
%
% Note that often IEEE papers with subfigures do not employ subfigure
% captions (using the optional argument to \subfloat), but instead will
% reference/describe all of them (a), (b), etc., within the main caption.


% An example of a floating table. Note that, for IEEE style tables, the 
% \caption command should come BEFORE the table. Table text will default to
% \footnotesize as IEEE normally uses this smaller font for tables.
% The \label must come after \caption as always.
%
%\begin{table}[!t]
%% increase table row spacing, adjust to taste
%\renewcommand{\arraystretch}{1.3}
% if using array.sty, it might be a good idea to tweak the value of
% \extrarowheight as needed to properly center the text within the cells
%\caption{An Example of a Table}
%\label{table_example}
%\centering
%% Some packages, such as MDW tools, offer better commands for making tables
%% than the plain LaTeX2e tabular which is used here.
%\begin{tabular}{|c||c|}
%\hline
%One & Two\\
%\hline
%Three & Four\\
%\hline
%\end{tabular}
%\end{table}


% Note that IEEE does not put floats in the very first column - or typically
% anywhere on the first page for that matter. Also, in-text middle ("here")
% positioning is not used. Most IEEE journals/conferences use top floats
% exclusively. Note that, LaTeX2e, unlike IEEE journals/conferences, places
% footnotes above bottom floats. This can be corrected via the \fnbelowfloat
% command of the stfloats package.



\section{Conclusion}
This paper considers problem of resource allocation for secondary network in the CRN. An algorithm is developed for choosing policies and scheduling on each timeslot to maximize a concave functions of the time average transmission rate vector of SUs, subject to capacity of channel and maximum collision tolerance of macro user equipment. The algorithm is based on Lyapunov optimization concepts and involves minimizing a \emph{drift-plus-penalty} over each timeslot. It can be applied to a variety of systems, including wireless networks, multihop wireless networks, peer-to-peer networks, and large classes of Markov decision problems.

\begin{thebibliography}
{1}
\bibitem{1}
I.F.Akyildiz et al., ``A Survey on Spectrum Management in Cognitive Radio Networks," IEEE Commun. Mag., vol. 46, no.4, pp.40-48, Apr.2008. 
\bibitem{2}
Mui Van Nguyen, Choong Seon Hong and Sungwon Lee, ``Cross-Layer Optimization for Congestion and Power Control in OFDM-Based Multi-Hop Cognitive Radio Networks, IEEE Transactions on Communications, Vol.60, No.8, August 2012. 
\bibitem{3}
Tran, N.H.; Choong-seon Hong, "Joint Rate Control and Spectrum Allocation under Packet Collision Constraint in Cognitive Radio Networks," Global Telecommunications Conference (GLOBECOM 2010), 2010 IEEE , vol., no., pp.1,5, 6-10 Dec. 2010
\bibitem{4}
Songlin Sun; Yanhong Ju; Yamao, Y., ``Overlay cognitive radio OFDM system for 4G cellular networks," Wireless Communications, IEEE , vol.20, no.2, pp.68,73, April 2013
\bibitem{5}
Wenxuan Guo; Xinming Huang, ``Maximizing throughput for overlaid cognitive radio networks," Military Communications Conference, 2009. MILCOM 2009. IEEE , vol., no., pp.1,7, 18-21 Oct. 2009
\bibitem{6}
Elalem, M.; Lian Zhao, ``Effective capacity optimization based on overlay cognitive radio network in gamma fading environment," Wireless Communications and Networking Conference (WCNC), 2013 IEEE , vol., no., pp.2999,3004, 7-10 April 2013
%\bibitem{7}
%Elalem, M.; Lian Zhao, ``Effective capacity optimization based on overlay cognitive radio network in gamma fading environment," Wireless Communications and Networking Conference (WCNC), 2013 IEEE , vol., no., pp.2999,3004, 7-10 April 2013
\bibitem{8}
Q. Zhao and B.M. Sadler, “A survey of dynamic spectrum access: signal
processing, networking, and regulatory policy,” IEEE Signal Processing
Magazine, vol. 24, no. 3, pp. 79-89, May 2007.
\bibitem{9}
M.~J. Neely. \emph{Stochastic Network Optimization with Application to Communication and Queueing Systems}. Morgan \& Claypool, 2010.
\bibitem{10} 
E. Altman. Constrained Markov Decision Processes. Boca Raton, FL: Chapman and Hall/CRC Press, 1999. 
\bibitem{11}
D.P.Bertsekas and J.N.Tsitsiklis. Neuro-Dynamic Programming. Belmont, MA: Athena Scientific, 1996.  
\bibitem{12}
R. Urgaonkar and M.~J. Neely, \emph{``Opportunistic Scheduling with Reliability Guarantees in Cognitive Radio Networks"} , IEEE INFOCOM, April 2008.
%\bibitem{13}
%M.~J. Neely. \emph{Stochastic Network Optimization with Application to Communication and Queueing Systems}. Morgan \& Claypool, 2010.
\bibitem{14}
L. Huang, G. Zhu and X. Du, \emph{``Cognitive Femtocell Networks: An Opportunistic Spectrum Access for Future Indoor Wireless Coverage"}, IEEE Wireless Communications, April 2013.
\bibitem{15}
M.~J. Neely, \emph{``Optimal Peer-to-Peer Scheduling for Mobile Wireless Networks with Redundantly Distributed Data"} , IEEE Transaction on Mobile Computing, 2013.
\bibitem{}
R. Burkard, M. Dell’Amico, S. Martello, \emph{``Assignment Problems"}, SIAM, ISBN 978-0-898716-63-4, 2009.
\bibitem{}
H. Venkataraman, G.~M. Muntean, \emph{``Cognitive Radio and its Application for Next Generation Cellular and Wireless Networks"}, Springer, ISBN: 978-94-007-1826-5, 2012
\bibitem{}
D.~P. Bertsekas. \emph{Nonlinear Programming}, 2nd Ed. Athena Scientific, 1999.
\bibitem{}
M.~J. Neely. \emph{``Engergy Optimal Control for Time Varying Wireless Networks"}, IEEE Transactions on Information Theory, Vol. 52, NO.7, July 2006.
\end{thebibliography}
% that's all folks
\end{document}


