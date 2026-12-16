# Awesome Multiagentics [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for multi-agent AI.

Start with [Foundations & surveys](#foundations--surveys), then use the [Key papers reading guide](#key-papers). Detailed paper catalogs cover [foundations and games](papers/foundations.md), [learning and communication](papers/learning-and-communication.md), and [teams and applications](papers/teams-and-applications.md).

## Contents

- [Foundations & surveys](#foundations--surveys)
- [Orchestration frameworks](#orchestration-frameworks)
- [Communication protocols & standards](#communication-protocols--standards)
- [Environments & simulation](#environments--simulation)
- [Benchmarks & evaluation](#benchmarks--evaluation)
- [Observability & trace tooling](#observability--trace-tooling)
- [Cooperative AI, coordination & game theory](#cooperative-ai-coordination--game-theory)
- [Safety, security & failure modes](#safety-security--failure-modes)
- [Datasets](#datasets)
- [Key papers](#key-papers)
  - [Agent foundations and architectures](#agent-foundations-and-architectures)
  - [Planning, task allocation, and constraints](#planning-task-allocation-and-constraints)
  - [Distributed systems and consensus](#distributed-systems-and-consensus)
  - [Game theory, mechanisms, and learning dynamics](#game-theory-mechanisms-and-learning-dynamics)
  - [Multi-agent reinforcement learning](#multi-agent-reinforcement-learning)
  - [Communication and emergent language](#communication-and-emergent-language)
  - [LLM team architectures and orchestration](#llm-team-architectures-and-orchestration)
  - [Debate, reasoning, and aggregation](#debate-reasoning-and-aggregation)
  - [Evaluation and failure analysis](#evaluation-and-failure-analysis)
  - [Safety, security, and verification](#safety-security-and-verification)
  - [Social simulation and negotiation](#social-simulation-and-negotiation)
  - [Human teamwork and collective intelligence](#human-teamwork-and-collective-intelligence)
  - [Robotics, swarms, and collective control](#robotics-swarms-and-collective-control)
- [Researchers & labs](#researchers--labs)
  - [Social simulation researchers](#social-simulation-researchers)
  - [Cooperative AI and game theory researchers](#cooperative-ai-and-game-theory-researchers)
  - [Behavioral game theory and experimental economics researchers](#behavioral-game-theory-and-experimental-economics-researchers)
  - [Classical multi-agent systems researchers](#classical-multi-agent-systems-researchers)
  - [Multi-agent learning researchers](#multi-agent-learning-researchers)
  - [LLM collaboration researchers](#llm-collaboration-researchers)
  - [Self-play and negotiation researchers](#self-play-and-negotiation-researchers)
  - [Agent safety and social intelligence researchers](#agent-safety-and-social-intelligence-researchers)
  - [Computational social science researchers](#computational-social-science-researchers)
  - [Human–AI collaboration and crowdsourcing researchers](#humanai-collaboration-and-crowdsourcing-researchers)
  - [Robotics and distributed control researchers](#robotics-and-distributed-control-researchers)
  - [Research labs and groups](#research-labs-and-groups)
- [Funders, programs & RFPs](#funders-programs--rfps)
- [Workshops, venues & communities](#workshops-venues--communities)
  - [Conferences and journals](#conferences-and-journals)
  - [Workshops](#workshops)
  - [Communities and summer schools](#communities-and-summer-schools)
  - [Competitions and past contests](#competitions-and-past-contests)
  - [Historical conference series](#historical-conference-series)
- [Contributing](#contributing)
- [License](#license)

## Foundations & surveys

- **[Multiagent Systems: Algorithmic, Game-Theoretic, and Logical Foundations](https://www.masfoundations.org/)**: Shoham and Leyton-Brown's graduate textbook on the formal foundations of multi-agent systems, available as a free PDF (Cambridge University Press, 2009).

- **[An Introduction to MultiAgent Systems (2nd ed.)](https://www.wiley.com/en-us/An+Introduction+to+MultiAgent+Systems,+2nd+Edition-p-9780470519462)**: Michael Wooldridge's standard textbook on classical multi-agent systems, covering agent architectures, interaction, and game-theoretic foundations (Wiley, 2009).

- **[Large Language Model Based Multi-agents: A Survey of Progress and Challenges](https://ijcai.org/proceedings/2024/890)**: Guo et al. survey LLM-based multi-agent systems across agent profiling, communication, and capability growth (IJCAI Survey Track, 2024; [preprint](https://arxiv.org/abs/2402.01680)).

- **[Multi-Agent Reinforcement Learning: Foundations and Modern Approaches](https://www.marl-book.com/)**: Stefano V. Albrecht, Filippos Christianos, and Lukas Schäfer introduce game models, solution concepts, foundational algorithms, and deep multi-agent reinforcement learning. Topics include centralized training with decentralized execution, value decomposition, parameter sharing, self-play, and experimental practice. The book includes accompanying Python implementations (MIT Press, 2024). Supplementary resources include [lecture slides](https://github.com/marl-book/slides), [recorded lectures from Stefano V. Albrecht’s 2024 IIIA-CSIC course](https://iiia.csic.es/en-us/marl-course/), and [coding exercises](https://github.com/marl-book/marl-book-exercises).

- **[Open Problems in Cooperative AI](https://arxiv.org/abs/2012.08630)**: Dafoe et al. set out a research agenda for building AI that can cooperate with humans and other agents (2020).

- **[Handbook of Collective Intelligence](https://mitpress.mit.edu/9780262029810/handbook-of-collective-intelligence/)**: Thomas W. Malone and Michael S. Bernstein edit an interdisciplinary introduction to collective intelligence. Chapters cover human-computer interaction, AI, animal behavior, crowd judgment, organizations, cognition, and peer production (MIT Press, 2015).

- **[Multi-Agent Collaboration Mechanisms: A Survey of LLMs](https://arxiv.org/abs/2501.06322)**: Tran et al. propose a framework characterizing LLM multi-agent collaboration by actors, types, structures, strategies, and coordination protocols (2025).

- **[LLM Multi-Agent Systems: Challenges and Open Problems](https://arxiv.org/abs/2402.03578)**: Han et al. catalog open problems in LLM multi-agent systems, including task allocation, reasoning, context, and memory (2024).

- **[Building effective agents](https://www.anthropic.com/research/building-effective-agents)**: Erik S. and Barry Zhang describe Anthropic’s workflow and agent patterns, including prompt chaining, routing, parallelization, orchestrator–workers, and evaluator–optimizer loops. The guide discusses tool interfaces, environmental feedback, and evaluation. This is practical engineering guidance; the publisher notes that tooling has changed since its original publication (2024).

- **[Multiagent Systems: A Modern Approach to Distributed Artificial Intelligence](https://mitpress.mit.edu/9780262232036/multiagent-systems/)**: Edited by Gerhard Weiss, this collection introduces multiagent systems and distributed artificial intelligence through theoretical and applied contributions from multiple researchers. It is intended for teaching, self-study, and reference (MIT Press, 1999).

- **[Learning and Games Boot Camp](https://simons.berkeley.edu/workshops/learning-games-boot-camp/schedule)**: A Simons Institute tutorial series with recording links on min-max optimization, learning in games, incentives, econometrics, and multi-agent reinforcement learning (2022).

- **[Computational Game Solving (CMU 15-888)](https://www.cs.cmu.edu/~sandholm/cs15-888F26/)**: Tuomas Sandholm and Ioannis Anagnostides’s Fall 2026 course on imperfect-information games, regret minimization, equilibrium computation, game abstraction, and real-time reasoning. Public materials include lecture slides, notes, and homework.

- **[A Comprehensive Survey of Multiagent Reinforcement Learning](https://csc.csudh.edu/btang/seminar/multiagent/survey1.pdf)**: Bușoniu, Babuška, and De Schutter classify multiagent reinforcement learning across cooperative, competitive, and mixed tasks, distinguishing stability from adaptation as learning goals (2008).

- **[A Survey and Critique of Multiagent Deep Reinforcement Learning](https://arxiv.org/abs/1810.05587)**: Pablo Hernandez-Leal, Bilal Kartal, and Matthew E. Taylor survey deep multiagent reinforcement learning, including adaptations of earlier learning methods, benchmarks, and practical challenges in implementation and computation. The overview covers literature through 2019 (Autonomous Agents and Multi-Agent Systems, 2019; linked revised preprint).

- **[Multi-Agent Reinforcement Learning: A Selective Overview of Theories and Algorithms](https://arxiv.org/abs/1911.10635)**: Kaiqing Zhang, Zhuoran Yang, and Tamer Başar review convergence and complexity analyses for cooperative, competitive, and mixed MARL. Topics include Markov and extensive-form games, networked agents, mean-field models, and policy-learning dynamics (Handbook of Reinforcement Learning and Control, 2021; linked revised preprint).

- **[Subjective Logic: A Formalism for Reasoning Under Uncertainty](https://link.springer.com/book/10.1007/978-3-319-42337-1)**: Audun Jøsang develops representations and operators for reasoning with uncertain probabilities. Topics include belief fusion, computational trust, trust networks, and Bayesian reputation systems (Springer, 2016; publisher description and contents). A free [FUSION 2022 tutorial](https://www.mn.uio.no/ifi/english/people/aca/josang/sl/subjective-logic-fusion-2022.pdf) introduces the formalism and trust reasoning.

- **[A Survey of Trust and Reputation Systems for Online Service Provision](https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jib2007-dss.pdf)**: Audun Jøsang, Roslan Ismail, and Colin Boyd review reputation semantics, centralized and distributed architectures, and reputation computation methods for online transactions. Their historical survey examines rating incentives, unfair feedback, identity changes, and ballot stuffing (Decision Support Systems, 2007; linked author manuscript).

- **[Autonomous agents modelling other agents: A comprehensive survey and open problems](https://www.cs.utexas.edu/~pstone/Papers/bib2html-links/AIJ18-Albrecht.pdf)**: Stefano V. Albrecht and Peter Stone survey methods for modelling other agents’ actions, goals, and beliefs. They compare assumptions across policy reconstruction, type-based reasoning, plan recognition, recursive reasoning, graphical models, and group modelling (Artificial Intelligence, 2018).

- **[A Survey of Learning in Multiagent Environments: Dealing with Non-Stationarity](https://arxiv.org/abs/1707.09183)**: Pablo Hernandez-Leal, Michael Kaisers, Tim Baarslag, and Enrique Munoz de Cote survey learning with changing opponents across game theory, reinforcement learning, and multi-armed bandits. Their taxonomy distinguishes ignoring changes, forgetting, responding to target opponents, learning opponent models, and recursive reasoning (2017 preprint; revised 2019).

- **[Emergent Multi-Agent Communication in the Deep Learning Era](https://arxiv.org/abs/2006.02419)**: Angeliki Lazaridou and Marco Baroni survey learned communication among deep-learning agents, including language emergence and interactive problem solving (2020 preprint).

- **[A Review of the Applications of Deep Learning-Based Emergent Communication](https://arxiv.org/abs/2407.03302)**: Brendon Boldt and David Mortensen review applications of learned multi-agent communication across machine learning, natural language processing, linguistics, and cognitive science. They distinguish internal research goals, task-driven applications, and knowledge-driven applications, with assessments of existing work and proposed research directions (TMLR, 2024).

- **[Signals: Evolution, Learning, and Information](https://academic.oup.com/book/3092)**: Brian Skyrms studies communication through signaling games, information theory, evolutionary dynamics, and learning. Topics include signal invention, compositionality, and networks of senders and receivers (Oxford University Press, 2010; publisher description and contents).

- **[A Course in Game Theory](https://www.economics.utoronto.ca/osborne/cgt/)**: Martin J. Osborne and Ariel Rubinstein introduce strategic games, extensive games with perfect and imperfect information, and coalitional games (MIT Press, 1994; publisher description and author contents).

- **[Algorithmic Game Theory](https://www.cs.cornell.edu/~eva/algorithmic-game-theory.pdf)**: Edited by Noam Nisan, Tim Roughgarden, Éva Tardos, and Vijay V. Vazirani, this collection covers equilibrium computation, algorithmic mechanism design, auctions, and equilibrium inefficiency, including applications to networks and information markets (Cambridge University Press, 2007).

- **[Topics in Multiagent Learning](https://www.mit.edu/~6.7980/)**: Constantinos Daskalakis and Gabriele Farina’s MIT course provides public lecture notes on equilibria, regret minimization, learning in games, extensive-form games, and equilibrium complexity (Fall 2026).

- **[Prediction, Learning, and Games](https://www.cambridge.org/core/books/prediction-learning-and-games/A05C9F6ABC752FAB8954C885D0065C8F)**: Nicolò Cesa-Bianchi and Gábor Lugosi develop prediction with expert advice, regret analysis, and learning with limited feedback. They connect these methods to repeated games, calibration, and correlated equilibrium (Cambridge University Press, 2006; publisher description and contents).

- **[The Price of Anarchy in Auctions](https://theory.stanford.edu/~tim/papers/jair.pdf)**: Tim Roughgarden, Vasilis Syrgkanis, and Éva Tardos survey smoothness arguments for auction welfare, extensions to incomplete information and no-regret learning, and composition across simultaneous auctions. Guarantees depend on the auction and valuation model; the survey also examines limitations under general bidder preferences (Journal of Artificial Intelligence Research, 2017).

- **[Formal Specification and Verification of Autonomous Robotic Systems: A Survey](https://mural.maynoothuniversity.ie/id/eprint/15092/1/MF_formal.pdf)**: Matt Luckcuck, Marie Farrell, Louise A. Dennis, Clare Dixon, and Michael Fisher survey formal methods for autonomous robotic software, including robot teams and swarms. They compare model checking, theorem proving, runtime monitoring, and integrated methods. The core literature search covers 2007–2018 (ACM Computing Surveys, 2019).

- **[Probabilistic Model Checking and Autonomy](https://www.cs.ox.ac.uk/people/david.parker/papers/arcras-pmc.pdf)**: Marta Kwiatkowska, Gethin Norman, and David Parker review probabilistic verification and strategy synthesis for autonomous systems. Coverage includes fully and partially observable Markov decision processes, turn-based and concurrent stochastic games, and temporal-logic specifications. Guarantees concern formal models and depend on observability and objective assumptions (Annual Review of Control, Robotics, and Autonomous Systems, 2022).

- **[Distributed Control of Robotic Networks: A Mathematical Approach to Motion Coordination Algorithms](https://fbullo.github.io/dcrn/download.html)**: Francesco Bullo, Jorge Cortés, and Sonia Martínez develop distributed algorithms for consensus, rendezvous, connectivity maintenance, deployment, and boundary estimation. Their robotic-network models specify communication, sensing, control, and processing capabilities (Princeton University Press, 2009; free author text).

- **[Graph Theoretic Methods in Multiagent Networks](https://press.princeton.edu/books/hardcover/9780691140612/graph-theoretic-methods-in-multiagent-networks)**: Mehran Mesbahi and Magnus Egerstedt develop graph-theoretic tools for analyzing and designing dynamic multiagent networks. Topics include agreement protocols on undirected, directed, switching, and random networks, formation control, distributed estimation, and games over networks (Princeton University Press, 2010).

- **[Game Theory and Control](https://www.annualreviews.org/content/journals/10.1146/annurev-control-060117-105102)**: Jason R. Marden and Jeff S. Shamma review connections between game theory and control, including zero-sum controller–environment games, team games with differing information, and distributed control through game design and adaptive rules (Annual Review of Control, Robotics, and Autonomous Systems, 2018; publisher abstract).

- **[Dynamic Noncooperative Game Theory](https://epubs.siam.org/doi/book/10.1137/1.9781611971132)**: Tamer Başar and Geert Jan Olsder develop dynamic and differential game theory for zero-sum and nonzero-sum settings, emphasizing information patterns and Nash and Stackelberg equilibria (originally 1982; linked revised SIAM edition, 1999; publisher description and contents).

- **[Probabilistic Theory of Mean Field Games with Applications I](https://link.springer.com/book/10.1007/978-3-319-58920-6)**: René Carmona and François Delarue develop a two-volume reference on probabilistic mean-field game theory. Volume I treats games without common noise, forward-backward stochastic differential equations, Wasserstein calculus, and mean-field control. [Volume II](https://link.springer.com/book/10.1007/978-3-319-56436-4) treats common noise, master equations, and finite-player approximations (Springer, 2018; publisher descriptions and contents).

- **[Fast and Flexible Multiagent Decision-Making](https://doi.org/10.1146/annurev-control-090523-100059)**: Leonard, Bizyaeva, and Franci review decentralized nonlinear opinion dynamics for multi-option decisions in networked agent systems. They cover bifurcation analysis, feedback, and applications to robot teams and collective behavior (Annual Review of Control, Robotics, and Autonomous Systems, 2024).

- **[A Concise Introduction to Decentralized POMDPs](https://www.fransoliehoek.net/pub-html/htmlfiles/b2hd-OliehoekAmato16book.html)**: Frans A. Oliehoek and Christopher Amato introduce cooperative planning with decentralized observations and survey exact and approximate solution methods (Springer, 2016).

- **[A Survey of Research in Distributed, Continual Planning](https://www.sri.com/publication/artificial-intelligence-pubs/a-survey-of-research-in-distributed-continual-planning/)**: Marie E. desJardins, Edmund H. Durfee, Charles L. Ortiz, Jr., and Michael J. Wolverton review distributed planning with interleaved execution, uncertainty, and replanning. The survey includes collaboration among computational agents and human planners in dynamic environments (AI Magazine, 1999).

- **[Cooperative Multi-Agent Learning: The State of the Art](https://link.springer.com/article/10.1007/s10458-005-2631-2)**: Liviu Panait and Sean Luke survey cooperative learning across reinforcement learning, evolutionary computation, game theory, and robotics. They distinguish single-learner team optimization from concurrent learning and examine communication, task decomposition, scalability, and adaptive dynamics (Autonomous Agents and Multi-Agent Systems, 2005; publisher abstract).

- **[Multiagent Systems: A Survey from a Machine Learning Perspective](https://www.cs.cmu.edu/~mmv/papers/MASsurvey.pdf)**: Peter Stone and Manuela Veloso organize multiagent systems by agent heterogeneity and communication, with an emphasis on machine-learning approaches. Pursuit and robotic-soccer examples illustrate the survey’s non-exhaustive framework (Autonomous Robots, 2000).

- **[Reasoning About Knowledge](https://mitpress.mit.edu/9780262562003/reasoning-about-knowledge/)**: Fagin, Halpern, Moses, and Vardi develop formal approaches to reasoning about agents’ knowledge and apply them to distributed systems, artificial intelligence, and game theory (MIT Press, 1995; linked paperback edition, 2004).

- **[The Theory of Learning in Games](https://mitpress.mit.edu/9780262061940/the-theory-of-learning-in-games/)**: Drew Fudenberg and David K. Levine examine learning processes in games and their relationship to equilibrium. The book develops models in which players adapt their behavior over time under limited rationality (MIT Press, 1998).

- **[Population Games and Evolutionary Dynamics](https://mitpress.mit.edu/9780262195874/population-games-and-evolutionary-dynamics/)**: William H. Sandholm develops population-game models and deterministic and stochastic evolutionary dynamics, including stability, convergence, and nonconvergence (MIT Press, 2010; publisher description and author contents).

- **[Policy Space Response Oracles: A Survey](https://ijcai.org/proceedings/2024/880)**: Bighashdel, Wang, McAleer, Savani, and Oliehoek survey policy-space response oracles, including their historical roots, strategy exploration, computational efficiency, and applications. They organize methods for selecting and expanding policy populations and discuss open research questions (IJCAI, 2024).

- **[Evolutionary Dynamics of Multi-Agent Learning: A Survey](https://ir.cwi.nl/pub/23776/23776A.pdf)**: Bloembergen, Tuyls, Hennes, and Kaisers survey evolutionary game-theoretic models of multi-agent reinforcement-learning dynamics. They organize work by stateless or multistate environments and discrete or continuous actions, with examples in automated trading and multi-robot collision avoidance (JAIR, 2015).

- **[Distributed Constraint Optimization Problems and Applications: A Survey](https://wyeoh.github.io/assets/pdf/jair-FiorettoPY18.pdf)**: Fioretto, Pontelli, and Yeoh classify DCOP models, solution methods, and applications, including extensions for dynamic and uncertain environments (JAIR, 2018).

- **[Empirical Game-Theoretic Analysis: A Survey](https://arxiv.org/abs/2403.04018)**: Michael P. Wellman, Karl Tuyls, and Amy Greenwald survey empirical game-theoretic analysis, which estimates game models through interaction with procedural environments. They organize methods for analyzing complex strategic settings, including markets, games, and cybersecurity (JAIR, 2025).

- **[Intelligent agents: theory and practice](https://www.cs.ox.ac.uk/people/michael.wooldridge/pubs/ker95.pdf)**: Wooldridge and Jennings survey agent theories, architectures, and programming languages, including formal representations of agency and practical approaches to building agents (The Knowledge Engineering Review, 1995).

- **[Opinion Dynamics and Learning in Social Networks](https://economics.mit.edu/sites/default/files/publications/Opinion%20Dynamics%20and%20Learning%20in%20Social%20Networks.p.pdf)**: Daron Acemoglu and Asuman Ozdaglar survey Bayesian and non-Bayesian social learning, including herding, weighted averaging, misinformation, and stubborn agents. They distinguish conditions for consensus, accurate information aggregation, and persistent disagreement (Dynamic Games and Applications, 2011).

- **[The Interdisciplinary Study of Coordination](https://crowston.syr.edu/sites/default/files/acmcs94.pdf)**: Malone and Crowston analyze coordination as managing dependencies among activities, including shared resources, producer–consumer relationships, and task–subtask relationships (ACM Computing Surveys, 1994).

- **[A survey of multi-agent organizational paradigms](https://mas.cs.umass.edu/Documents/bhorling/horling-paradigms.pdf)**: Bryan Horling and Victor Lesser survey hierarchies, holarchies, coalitions, teams, congregations, societies, federations, markets, and matrix organizations. They compare organizational characteristics and describe construction and maintenance approaches (The Knowledge Engineering Review, 2004 issue; linked May 2005 author version).

- **[Automated Negotiation: Prospects, Methods and Challenges](https://jmvidal.cse.sc.edu/library/jennings01a.pdf)**: N. R. Jennings, P. Faratin, A. R. Lomuscio, S. Parsons, M. Wooldridge, and C. Sierra organize automated negotiation around interaction protocols, negotiation objects, and agents’ decision models. They assess game-theoretic, heuristic, and argumentation-based approaches, with emphasis on their own research (Group Decision and Negotiation, 2001).

- **[Trust in multi-agent systems](https://www.cambridge.org/core/journals/knowledge-engineering-review/article/abs/trust-in-multiagent-systems/C5B2F5A2B8D66354CB04F2148BF144F2)**: Sarvapali D. Ramchurn, Dong Huynh, and Nicholas R. Jennings survey computational trust in open multi-agent systems. They compare major models’ strengths and weaknesses and identify research gaps (The Knowledge Engineering Review, 2004 issue; published online 2005).

- **[Swarm Intelligence: From Natural to Artificial Systems](https://academic.oup.com/book/40811)**: Eric Bonabeau, Marco Dorigo, and Guy Theraulaz connect social-insect coordination with algorithms, multiagent systems, and robotics. Topics include foraging, task allocation, sorting, construction, and cooperative transport (Oxford University Press, 1999).

- **[Artificial Collective Intelligence Engineering: A Survey of Concepts and Perspectives](https://cris.unibo.it/retrieve/fcc3957d-bd8e-4822-bc2f-83d61fb62c31/artl_a_00408_Casadei.pdf)**: Roberto Casadei maps concepts, models, measurement questions, and engineering approaches for artificial collective intelligence. This scoping review emphasizes cyber-physical collectives of interconnected computing devices, potentially including humans (Artificial Life, 2023).

- **[Beyond collective intelligence: Collective adaptation](https://pc.cogs.indiana.edu/papers/collectiveadaptation.pdf)**: Galesic et al. review collective adaptation through interacting social integration strategies, social environments, and problem structures. They discuss path dependence, collective myopia, and modeling approaches for changing tasks and networks (Journal of the Royal Society Interface, 2023).

- **[Amorphous Computing](https://ssr.princeton.edu/publications/amorphous-computing)**: Abelson et al. set out a research agenda for programming large collections of unreliable, irregularly placed computing elements through local interactions. They describe biologically inspired methods for spatial organization and pattern formation (Communications of the ACM, 2000).

- **[Aggregate Programming for the Internet of Things](https://jakebeal.github.io/Publications/Computer-AggregateProgramming-2015.pdf)**: Beal, Pianini, and Viroli describe field calculus and building-block APIs for programming collections of spatially distributed devices. They illustrate service composition with crowd-estimation and warning simulations using recorded movement traces (Computer, 2015).

- **[From distributed coordination to field calculus and aggregate computing](https://jakebeal.github.io/Publications/JLAMP19-AggregateProgramming-survey.pdf)**: Viroli et al. survey the development of field-based coordination, field calculus, and aggregate computing. They cover formal semantics, reusable coordination components, implementations, and open research directions (Journal of Logical and Algebraic Methods in Programming, 2019).


- **[Swarm Robotics: A Formal Approach](https://link.springer.com/book/10.1007/978-3-032-10584-4)**: Heiko Hamann introduces swarm-system modeling, formal design methods, and collective decision-making, with examples of aggregation, flocking, task allocation, and self-assembly (Springer, 2018; linked second edition, 2026; publisher preview and contents).

- **[Distributed Algorithms](https://groups.csail.mit.edu/tds/distalgs.html)**: Nancy A. Lynch develops automata-based models for distributed algorithms, including consensus, communication, resource allocation, and synchronization. Results are organized by timing assumptions and by shared-memory or message-passing communication (Morgan Kaufmann, 1996).

- **[Handbook of Computational Social Choice](https://www.cambridge.org/core/books/handbook-of-computational-social-choice/8AF63E87F76A5FC974D5E73536C52BD6)**: Edited by Brandt, Conitzer, Endriss, Lang, and Procaccia, this reference covers voting, preference aggregation, allocation, and collective decision-making (Cambridge University Press, 2016).

- **[Multi-Winner Voting with Approval Preferences](https://link.springer.com/book/10.1007/978-3-031-09016-5)**: Martin Lackner and Piotr Skowron introduce approval-based committee voting, with chapters on voting rules, axiomatic properties, proportionality, algorithms, computational complexity, and applications (Springer, 2023; released November 2022; open access).

- **[Preference Restrictions in Computational Social Choice: A Survey](https://arxiv.org/abs/2205.09092)**: Edith Elkind, Martin Lackner, and Dominik Peters survey restricted preference domains, including single-peaked, single-crossing, and Euclidean preferences. They examine domain recognition, winner determination, and strategic voting under these restrictions (2022 manuscript; revised March 2025).

- **[Fair Division and Collective Welfare](https://mitpress.mit.edu/9780262134231/fair-division-and-collective-welfare/)**: Hervé Moulin examines axiomatic approaches to fair division and collective welfare, including utilitarian, Nash, and leximin criteria, voting, the Shapley value, and resource allocation (MIT Press, 2003; publisher description).

- **[Fair division of indivisible goods: Recent progress and open questions](https://eprints.gla.ac.uk/301939/1/301939.pdf)**: Amanatidis et al. survey algorithms and fairness relaxations for allocating indivisible goods, primarily under nonnegative additive valuations. Topics include envy-freeness up to one or any good, maximin share, efficiency, and truthfulness. The research outlook reflects the literature in 2023 (Artificial Intelligence, 2023).

- **[Mixed Fair Division: A Survey](https://www.jair.org/index.php/jair/article/view/15800)**: Shengxin Liu, Xinhang Lu, Mashbat Suzuki, and Toby Walsh survey allocation of mixed goods and chores, combinations of divisible and indivisible goods, and indivisible goods with subsidies. They review fairness notions, algorithms, and open questions, primarily under additive utilities (Journal of Artificial Intelligence Research, 2024).

- **[Rules of Encounter: Designing Conventions for Automated Negotiation among Computers](https://mitpress.mit.edu/9780262181594/rules-of-encounter/)**: Rosenschein and Zlotkin study interaction protocols for autonomous agents with different goals through game-theoretic models of negotiation (MIT Press, 1994).

- **[Strategic Negotiation in Multiagent Environments](https://mitpress.mit.edu/9780262112642/strategic-negotiation-in-multiagent-environments/)**: Sarit Kraus develops strategic negotiation methods for self-interested agents using game theory, economic models, and AI techniques (MIT Press, 2001).

- **[Programming Multi-Agent Systems in AgentSpeak using Jason](https://onlinelibrary.wiley.com/doi/book/10.1002/9780470061848)**: Rafael H. Bordini, Jomi Fred Hübner, and Michael Wooldridge explain Jason’s AgentSpeak language, BDI reasoning cycle, environments, communication, and formal semantics, with programming examples and two case studies (Wiley, 2007).

- **[On agent-based software engineering](https://jmvidal.cse.sc.edu/library/abse.pdf)**: Nicholas R. Jennings analyzes agent-based software engineering through autonomous components, high-level interactions, and explicit organizational relationships. The qualitative account also discusses disadvantages of the approach (Artificial Intelligence, 2000).

- **[Trends in Cooperative Distributed Problem Solving](https://mas.cs.umass.edu/pub/paper_detail.php/170)**: Durfee, Lesser, and Corkill survey cooperative distributed problem solving, including task decomposition, coordination, communication, and integration of interdependent partial solutions (IEEE Transactions on Knowledge and Data Engineering, 1989).


- **[Readings in Distributed Artificial Intelligence](https://api.pageplace.de/preview/DT0400.9781483214443_A23862463/preview-9781483214443_A23862463.pdf)**: Edited by Alan H. Bond and Les Gasser, this collection organizes early distributed AI research around task allocation, coordination, communication, uncertainty, organizational models, and implementation frameworks (Morgan Kaufmann, 1988; publisher preview).

- **[Distributed Artificial Intelligence, Volume II](https://api.pageplace.de/preview/DT0400.9781483294810_A23889093/preview-9781483294810_A23889093.pdf)**: Edited by Les Gasser and Michael N. Huhns, this collection presents nineteen early distributed-AI papers on agent societies, negotiation, cooperative planning, architectures, and applications. Topics include organizational knowledge and heterogeneous problem solving (Pitman/Morgan Kaufmann, 1989; publisher preview).

- **[Machine behaviour](https://www.eva.mpg.de/fileadmin/content_files/ecology/pdfs/Rahwan_et_al_2019_machine_behaviour.pdf)**: Rahwan et al. propose an interdisciplinary research agenda for studying individual machines, interactions among machines, and hybrid human–machine systems. Their review examines collective coordination, environmental context, and technical, legal, and institutional barriers to empirical study (Nature, 2019).

- **[Collective Behavior](https://www.gureckislab.org/publications/GoldstoneGureckisTopics09.pdf)**: Robert L. Goldstone and Todd M. Gureckis compare collective systems through individual motivations, interactions, dynamics, and group outcomes. Cases include crowd judgments, bee swarms, path formation, sports teams, resource use, and online innovation. This is adjacent cognitive-science synthesis, without demonstrated transfer to AI teams (Topics in Cognitive Science, 2009).

- **[An Introduction to Collective Intelligence](https://arxiv.org/abs/cs/9908014)**: David H. Wolpert and Kagan Tumer survey COIN design: assigning rewards to decentralized learning agents against a specified system-wide utility function. Examples include packet routing, leader–follower systems, and the El Farol bar problem (1999 preprint; NASA-ARC-IC-99-63).

- **[Enabling Technology for Knowledge Sharing](https://userpages.cs.umbc.edu/finin/papers/aim91/)**: Neches et al. outline infrastructure for sharing knowledge and reasoning services across systems, including interchange languages, communication protocols, and shared ontologies. The article presents the Knowledge-Sharing Effort’s research agenda (AI Magazine, 1991).

- **[Handbook of Epistemic Logic](https://www.collegepublications.co.uk/handbooks/?00002=)**: Hans van Ditmarsch, Joseph Y. Halpern, Wiebe van der Hoek, and Barteld Kooi edit a reference on knowledge and belief, awareness, probability, epistemic change, model checking, game theory, agency, ability, and security protocols (College Publications, 2015).

- **[Epistemic Game Theory: Reasoning and Choice](https://www.cambridge.org/core/books/epistemic-game-theory/21FD6D87C66B3BCF1B6D880A10D71D51)**: Andrés Perea develops epistemic approaches to choice in static and dynamic games, including belief hierarchies, common belief in rationality, lexicographic beliefs, and conditional beliefs. The book relates reasoning assumptions to solution concepts and iterative choice procedures (Cambridge University Press, 2012).

- **[Dynamic Epistemic Logic](https://link.springer.com/book/10.1007/978-1-4020-5839-4)**: Hans van Ditmarsch, Wiebe van der Hoek, and Barteld Kooi develop logics for knowledge change in multi-agent systems, including public announcements, epistemic actions, and belief revision. The book presents proof systems, completeness results, and expressivity comparisons (Springer, published 2007; copyright 2008).

- **[Logical Dynamics of Information and Interaction](https://www.cambridge.org/core/books/logical-dynamics-of-information-and-interaction/C6007450DC8C99C2CD35BA50FE3ACA5F)**: Johan van Benthem develops dynamic logics of inference, observation, questions, and communication. The book connects knowledge and belief change with preferences, temporal processes, collective agency, and strategic interaction (Cambridge University Press, first published 2011; publisher description and contents).

- **[A Gentle Introduction to Epistemic Planning: The DEL Approach](https://arxiv.org/abs/1703.02192)**: Thomas Bolander introduces DEL-based epistemic planning through worked examples, progressing from STRIPS and belief states to epistemic actions, policies, and multi-agent coordination. The tutorial also discusses decidability limits and alternative approaches (EPTCS, 2017).

- **[Handbook of Formal Argumentation, Volume 1](https://www.collegepublications.co.uk/handbooks/?00003=)**: Pietro Baroni, Dov Gabbay, Massimiliano Giacomin, and Leendert van der Torre edit a reference covering argumentation formalisms, dialogues, computational complexity, implementations, and semantic analysis (College Publications, 2018).

- **[An introduction to argumentation semantics](https://pietro-baroni.unibs.it/paperpages/RI-26.htm)**: Pietro Baroni, Martin Caminada, and Massimiliano Giacomin survey abstract-argumentation semantics through extension-based and labelling-based approaches. They compare acceptance criteria, evaluation properties, and notions of justification and skepticism (The Knowledge Engineering Review, 2011; author metadata and abstract).

- **[Handbook of Normative Multiagent Systems](https://www.collegepublications.co.uk/handbooks/?00004=)**: Amit Chopra, Leendert van der Torre, Harko Verhagen, and Serena Villata edit a reference on norm modeling, verification, dynamics, violations, institutions, interaction protocols, and logical analysis (College Publications, 2018).

- **[A Review of Norms and Normative Multiagent Systems](https://onlinelibrary.wiley.com/doi/10.1155/2014/684587)**: Mahmoud et al. review norm definitions, classifications, agent architectures, and processes for norm creation, enforcement, emergence, and adoption. They propose a norm life-cycle model based on this literature (The Scientific World Journal, 2014).

- **[A Survey on One-To-Many Negotiation: A Taxonomy of Interdependency](https://ijcai.org/proceedings/2025/1159)**: Tamara C.P. Florijn, Pınar Yolum, and Tim Baarslag survey one-to-many negotiation through a common message-and-utility model. Their taxonomy classifies dependencies among bilateral subnegotiations, including constraints across deals and shared budgets (IJCAI, 2025).

- **[Deep mechanism design: Learning social and economic policies for human benefit](https://www.pnas.org/doi/pdf/10.1073/pnas.2319949121)**: Tacchetti et al. review neural-network and reinforcement-learning methods for designing auctions, taxation, and redistribution policies. The perspective examines human preference modeling, strategic behavior, and methodological and ethical limitations (PNAS, 2025).

- **[Mechanism design meets large language models: Foundations and frontiers](https://www.sciencedirect.com/science/article/pii/S3051390126000334)**: Baiting Chen, Tong Zhu, Xuanang Li, Yichi Zhang, and Xiaowu Dai survey language models as participants and interfaces in economic mechanisms, alongside incentive-aware evaluation, alignment, and training of language models. Topics include negotiation, preference elicitation, and markets for model services (Statistical Learning and Data Science, 2026 journal pre-proof).

- **[Agent-based computational models and generative social science](https://cdanfort.w3.uvm.edu/csc-reading-group/epstein-complexity-1999.pdf)**: Joshua M. Epstein argues for generative explanation through agent-based models, in which specified local interactions produce aggregate social patterns. He discusses empirical model selection, bounded rationality, and computational limits as methodological issues (Complexity, 1999).

- **[Growing Artificial Societies: Social Science from the Bottom Up](https://www.brookings.edu/books/growing-artificial-societies/)**: Joshua M. Epstein and Robert L. Axtell develop Sugarscape, an agent-based simulation of resource gathering, population change, cultural transmission, and trade. The book studies aggregate social patterns produced by specified local rules (Brookings Institution Press and MIT Press, 1996; publisher description).

- **[Agent-Based and Individual-Based Modeling: A Practical Introduction, Second Edition](https://press.princeton.edu/books/paperback/9780691190839/agent-based-and-individual-based-modeling)**: Steven F. Railsback and Volker Grimm introduce model design, implementation, documentation, and analysis using NetLogo. Topics include agent interactions, scheduling, collectives, pattern-oriented modeling, calibration, and sensitivity analysis (Princeton University Press, second edition, 2019; publisher description and contents).

- **[Parallel and Distributed Computation: Numerical Methods](https://www.mit.edu/~dimitrib/pdc.html)**: Dimitri P. Bertsekas and John N. Tsitsiklis develop parallel and distributed numerical methods, including synchronous and asynchronous optimization, dynamic programming, and network algorithms. They examine convergence, communication, and synchronization under explicit algorithmic models (originally 1989; author description and contents).

- **[Distributed Optimization and Statistical Learning via the Alternating Direction Method of Multipliers](https://web.stanford.edu/~boyd/papers/admm_distr_stats.html)**: Boyd et al. review ADMM, which coordinates local optimization subproblems through augmented-Lagrangian and dual updates. They develop consensus, sharing, and distributed model-fitting formulations. Basic convergence guarantees require convexity and a saddle point; nonconvex applications are heuristic (Foundations and Trends in Machine Learning, 2011; adjacent optimization foundation).

- **[Adaptation, Learning, and Optimization over Networks](https://asl.epfl.ch/asl-book/adaptation-learning-and-optimization-over-networks/)**: Ali H. Sayed develops distributed adaptation and learning from streaming data through local network interactions. The monograph compares incremental, consensus, and diffusion strategies and analyzes mean-square stability and steady-state performance under explicit graph, cost-function, gradient-noise, and step-size assumptions (Foundations and Trends in Machine Learning, 2014; [author-hosted text](https://asl.epfl.ch/wp-content/uploads/publications/books/now_2014/book.pdf)).

- **[Communication Complexity](https://www.cambridge.org/core/books/communication-complexity/427E022FCBAC3FB5CEE4D39008D1E118)**: Eyal Kushilevitz and Noam Nisan survey mathematical models of the communication required for distributed computation, including two-party protocols, randomization, and multiparty models. Applications include computer networks, circuits, and data structures (Cambridge University Press, 1997; publisher description and contents).

- **[Actors: A Model of Concurrent Computation in Distributed Systems](https://mitpress.mit.edu/9780262511414/actors/)**: Gul Agha formalizes actor computation through a language and mathematical model for asynchronous interaction among independently executing components (MIT Press, 1986).

- **[Petri Nets](https://courses.cs.umbc.edu/cmsc481/peterson.pdf)**: James L. Peterson surveys Petri nets for modeling asynchronous concurrent systems through places, transitions, and token markings. The tutorial covers execution, system-modeling examples, and analysis questions (ACM Computing Surveys, 1977; historical survey).

- **[Group Performance and Decision Making](https://www.annualreviews.org/content/journals/10.1146/annurev.psych.55.090902.142009)**: Kerr and Tindale review human-group performance, including process gains and losses, motivation, resource coordination, preference combination, and information processing (Annual Review of Psychology, 2004).

- **[Governing the Commons: The Evolution of Institutions for Collective Action](https://www.cambridge.org/core/books/governing-the-commons/7AB7AE11BADA84409C34815CC288CD79)**: Elinor Ostrom develops an institutional framework for common-pool-resource governance through successful and unsuccessful human cases, including irrigation systems, fisheries, and communal land. The book examines self-organization, institutional change, and governance failures. Transfer to AI-agent societies is unverified (Cambridge University Press, 1990; publisher description and contents).

- **[The Logic of Collective Action: Public Goods and the Theory of Groups](https://www.degruyterbrill.com/document/doi/10.4159/9780674041660/html)**: Mancur Olson examines incentives to contribute to collective goods, differences between small and large groups, and organizational arrangements for collective action. Applications include labor unions, pressure groups, and corporations (Harvard University Press, 1965; linked version includes the 1971 preface and appendix; publisher description and contents).

- **[Cooperative Heterogeneous Multi-Robot Systems: A Survey](https://scholarworks.aub.edu.lb/items/2ca4c068-f8fa-49b0-905b-a84744415147)**: Yara Rizk, Mariette Awad, and Edward W. Tunstel survey cooperative heterogeneous robot teams through task decomposition, coalition formation, allocation, perception, planning, and control. The survey excludes communication protocols, consensus, credit assignment, and hardware design (ACM Computing Surveys, 2019).

- **[Distributed Cognition: Toward a New Foundation for Human-Computer Interaction Research](https://hci.ucsd.edu/hollan/Pubs/tochi-revised.pdf)**: Hollan, Hutchins, and Kirsh develop a framework for analyzing information processing across people, artifacts, and time in human–computer interaction (TOCHI, 2000; author final revision).

- **[Exploration and Exploitation in Organizational Learning](https://hiveresearchlab.org/wp-content/uploads/2013/12/march_1991_exploration_and_exploitation_in_organizational_learning.pdf)**: James G. March models mutual learning between individuals and an organizational code and examines trade-offs between developing new knowledge and refining existing knowledge (Organization Science, 1991).

- **[Self-Organization in Biological Systems](https://press.princeton.edu/books/paperback/9780691116242/self-organization-in-biological-systems)**: Scott Camazine, Jean-Louis Deneubourg, Nigel R. Franks, James Sneyd, Guy Theraulaz, and Eric Bonabeau examine how local interactions produce collective biological structures and behavior, including schooling, synchronization, foraging, and nest construction. This is biological background for self-organizing systems (Princeton University Press, 2001; linked paperback edition, 2003).

- **[The Society of Mind](https://www.simonandschuster.com/books/Society-Of-Mind/Marvin-Minsky/9780671657130)**: Marvin Minsky presents intelligence as the interaction of simpler mental agents, a conceptual foundation for specialist-agent architectures (1986; linked paperback edition, 1988).

- **[Administrative Behavior](https://www.simonandschuster.com/books/Administrative-Behavior-4th-Edition/Herbert-A-Simon/9780684835822)**: Herbert A. Simon analyzes organizations through participants’ decision-making, including authority, communication, and organizational identification (originally 1947; linked fourth edition, 1997; publisher description and excerpt).

- **[Organizations](https://www.wiley.com/en-gb/shop/general-introductory-business-management/organizations-2nd-edition-p-9780631186311)**: James G. March and Herbert A. Simon, with Harold Guetzkow’s collaboration, analyze organizational decision-making through cognitive limits, attention, search, information flow, and coordination. This is theory about human organizations (originally 1958; linked second edition, 1993; publisher metadata and [authors’ introduction](https://iiif.library.cmu.edu/file/Simon_box00070_fld05373_bdl0001_doc0001/Simon_box00070_fld05373_bdl0001_doc0001.pdf) checked).

- **[Organizations in Action: Social Science Bases of Administrative Theory](https://api.pageplace.de/preview/DT0400.9781351501101_A30394418/preview-9781351501101_A30394418.pdf)**: James D. Thompson analyzes organizational design in relation to technology, coordination demands, and environmental pressures. This is adjacent theory about human organizations (originally 1967; linked reprint preview, contents, and introductory material).

- **[Convention: A Philosophical Study](https://onlinelibrary.wiley.com/doi/book/10.1002/9780470693711)**: David Lewis analyzes conventions as regular solutions to recurring coordination problems and applies the account to communication and language (1969; linked edition, 2002).

- **[Culture and the Evolutionary Process](https://press.uchicago.edu/ucp/books/book/chicago/C/bo5970597.html)**: Robert Boyd and Peter J. Richerson develop mathematical models of cultural transmission, including guided variation, biased copying, conformity, and the evolution of cooperation. This is human cultural-evolution theory; transfer to AI teams is unverified (University of Chicago Press, 1985).

- **[Intention, Plans and Practical Reason](https://press.uchicago.edu/ucp/books/book/distributed/I/bo3629095.html)**: Michael E. Bratman develops a planning theory of intention, treating intentions as elements of partial action plans that organize practical reasoning over time and socially. This is philosophical background for planning agents (originally 1987; publisher description and contents).

- **[Speech Acts: An Essay in the Philosophy of Language](https://www.cambridge.org/core/books/speech-acts/D2D7B03E472C8A390ED60B86E08640E7)**: John R. Searle develops a rule-based account of speech acts, distinguishing kinds of communicative acts and relating their performance conditions to semantic rules. This is philosophical background for agent communication (Cambridge University Press, 1969; publisher metadata, contents, and chapter summary).

- **[How To Do Things With Words: The William James Lectures delivered at Harvard University in 1955](https://academic.oup.com/book/5162)**: J. L. Austin develops an account of utterances as actions with different illocutionary forces. This is philosophical background for speech-act approaches to agent communication (originally 1962; linked Oxford edition, 1975; publisher summary).

- **[The Uses of Argument](https://www.cambridge.org/core/books/the-uses-of-argument/26CF801BC12004587B66778297D5567C)**: Stephen E. Toulmin analyzes the structure and justification of arguments, including data, warrants, and backing, and examines how standards of assessment vary across fields. This is conceptual argumentation background (1958; updated edition, 2003; [publisher frontmatter](https://assets.cambridge.org/97805218/27485/frontmatter/9780521827485_frontmatter.pdf)).

- **[End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions](https://arxiv.org/abs/2612.10434)**: Bhattacharjya et al. survey inference-time collaboration across computing tiers. Their narrative review organizes model partitioning, task delegation, distributed state, and runtime scheduling across language, vision-language, embodied, and agentic workloads. It distinguishes mechanisms and evaluation settings across the reviewed systems (2026 preprint).

## Orchestration frameworks

- **[LangGraph](https://github.com/langchain-ai/langgraph)**: A low-level orchestration framework from LangChain for building stateful, long-running multi-agent systems as graphs.

- **[OpenAI Agents SDK](https://github.com/openai/openai-agents-python)**: OpenAI's Python SDK for building multi-agent workflows with handoffs, guardrails, and tracing across many LLM providers. Its educational predecessor, [Swarm](https://github.com/openai/swarm), is superseded by this SDK.

- **[Microsoft Agent Framework](https://github.com/microsoft/agent-framework)**: Microsoft's multi-language framework for building production agents and multi-agent workflows in .NET and Python, positioned as the successor to AutoGen and Semantic Kernel. [AutoGen](https://github.com/microsoft/autogen), its archived predecessor, remains available as a historical reference.

- **[Google Agent Development Kit (ADK)](https://github.com/google/adk-python)**: Google's code-first Python toolkit for building, evaluating, and deploying agents and multi-agent systems.

- **[CrewAI](https://github.com/crewAIInc/crewAI)**: A Python framework for orchestrating role-playing autonomous agents that collaborate through Crews and event-driven Flows.

- **[CAMEL](https://github.com/camel-ai/camel)**: A Python framework for building and studying communicative multi-agent systems and large-scale agent societies.

- **[AgentScope](https://github.com/agentscope-ai/agentscope)**: A Python agent framework supporting asynchronous agent interaction, team coordination, evaluation, and deployment.

- **[Pydantic AI](https://github.com/pydantic/pydantic-ai)**: The Pydantic team's typed Python agent framework supports agent delegation, programmatic handoffs, and graph-based coordination.

- **[Strands Agents](https://github.com/strands-agents/harness-sdk)**: An open-source agent SDK supporting agents-as-tools, graph coordination, and autonomous handoffs. Execution and handoff limits are configurable.

- **[Jason](https://jason-lang.github.io/)**: An open-source interpreter for an extended AgentSpeak language, with BDI agent programming, speech-act communication, plan-failure handling, and customizable agent reasoning.

- **[JaCaMo](https://jacamo-lang.github.io/)**: A multi-agent programming platform integrating Jason agents, CArtAgO environments, and MOISE organizational specifications.

- **[SPADE](https://spadeagents.eu/)**: An open-source Python multi-agent platform with XMPP messaging, asynchronous agent behaviours, presence notification, and support for FIPA message metadata.

- **[MetaGPT](https://github.com/geekan/MetaGPT)**: A multi-agent framework that assigns software-company roles to LLM agents to turn a one-line requirement into software artifacts.

- **[ChatDev](https://github.com/OpenBMB/ChatDev)**: A configurable multi-agent orchestration platform for workflows such as data visualization, 3D generation, and research. The legacy ChatDev 1.0 simulates a virtual software company.

- **[AG2](https://github.com/ag2ai/ag2)**: A fork of the original AutoGen for building conversable agents and multi-agent workflows.

- **[Magentic-One](https://microsoft.github.io/autogen/stable/user-guide/agentchat-user-guide/magentic-one.html)**: A generalist multi-agent system built on AutoGen AgentChat that uses an orchestrator plus specialized agents to solve open-ended web and file tasks.

- **[Microsoft Semantic Kernel](https://github.com/microsoft/semantic-kernel)**: A model-agnostic SDK from Microsoft for integrating LLMs and building agents in C#, Python, and Java.

- **[LangChain](https://github.com/langchain-ai/langchain)**: A Python framework for building LLM applications and agents by chaining together models, tools, and integrations.

- **[LlamaIndex](https://github.com/run-llama/llama_index)**: A data framework for LLM applications that includes agent and multi-agent workflow capabilities over user data.

- **[Jadex Active Components](https://github.com/actoron/jadex)**: A Java framework for distributed applications built from active components with provided and required services. It supports BDI agents and BPMN workflows, with service-based communication across components.

- **[MCAPL](https://joss.theoj.org/papers/10.21105/joss.00617)**: Louise A. Dennis describes a framework combining the Agent Infrastructure Layer for BDI-language interpreters with the Agent JavaPathFinder model checker. It checks specified linear temporal logic properties of modeled agent programs (JOSS, 2018).

## Communication protocols & standards

- **[Agent2Agent (A2A)](https://a2a-protocol.org/)**: An open protocol, originally developed by Google and now hosted by the Linux Foundation, that lets independent AI agents discover one another and exchange tasks and messages across vendors and frameworks. IBM Research’s BeeAI [Agent Communication Protocol (ACP)](https://agentcommunicationprotocol.dev/) merged into A2A in 2025; its users are directed to migrate.

- **[Model Context Protocol (MCP)](https://modelcontextprotocol.io/)**: An open standard, originally from Anthropic and now contributed to the Linux Foundation's Agentic AI Foundation, that connects AI applications to external data sources, tools, and prompts.
- **[FIPA ACL Message Structure Specification](http://www.fipa.org/specs/fipa00061/SC00061G.html)**: The 2002 FIPA standard defining the message structure of the Agent Communication Language, a historical reference for interoperable multi-agent communication.

- **[KQML](https://research.cs.umbc.edu/kqml/)**: The UMBC resource hub for the Knowledge Query and Manipulation Language, an early-1990s DARPA-sponsored language and protocol for knowledge exchange among software agents.
- **[Agent Communication Languages: Rethinking the Principles](https://www.csc2.ncsu.edu/faculty/mpsingh/papers/mas/computer-acl-98.pdf)**: Munindar P. Singh argues for communication semantics grounded in public social interaction and commitments (Computer, 1998).
- **[Verifiable Semantics for Agent Communication Languages](https://www.cs.ox.ac.uk/people/michael.wooldridge/pubs/icmas98.pdf)**: Michael Wooldridge defines a formal framework for determining whether an independent observer can verify semantic conformance in specified agent communication systems (ICMAS, 1998).
- **[Information-Driven Interaction-Oriented Programming: BSPL, the Blindingly Simple Protocol Language](https://www.csc2.ncsu.edu/faculty/mpsingh/papers/mas/AAMAS-11-IBIOP.pdf)**: Munindar P. Singh specifies multiagent communication protocols through message schemas, information dependencies, and protocol composition. The model assumes unique enactment keys, required parameter bindings, and immutable bindings within an enactment. Evaluation uses protocol examples from the literature (AAMAS, 2011).
- **[AGNTCY / Internet of Agents](https://docs.agntcy.org/)**: A Linux Foundation project, initially open-sourced by Cisco, providing infrastructure for agent discovery, identity, messaging, and observability across multi-agent systems.
- **[Agent Network Protocol (ANP)](https://github.com/agent-network-protocol/AgentNetworkProtocol)**: An open-source protocol using W3C Decentralized Identifiers to provide identity, encrypted communication, and capability discovery for agent-to-agent collaboration.

## Environments & simulation

- **[PettingZoo](https://github.com/Farama-Foundation/PettingZoo)**: A Python API standard and environment suite for multi-agent reinforcement learning, maintained by the Farama Foundation. Its [official documentation](https://pettingzoo.farama.org/) describes the AEC API for sequential, turn-based environments and the Parallel API for simultaneous actions.

- **[MPE2](https://mpe2.farama.org/)**: Farama’s maintained successor to PettingZoo MPE provides communication-oriented particle environments for cooperative and adversarial multi-agent reinforcement learning. It supports PettingZoo’s Agent Environment Cycle and Parallel APIs.

- **[OpenSpiel](https://github.com/google-deepmind/open_spiel)**: A DeepMind collection of environments and algorithms for research in games and multi-agent reinforcement learning.

- **[Gambit](https://www.gambit-project.org/)**: Open-source tools for constructing and analyzing finite extensive-form and strategic-form games, with Nash-equilibrium solvers, a Python interface, a graphical editor, and command-line programs.

- **[Overcooked-AI](https://github.com/HumanCompatibleAI/overcooked_ai)**: A cooperative cooking environment from Carroll et al. for studying coordination with human partners and unfamiliar policies (NeurIPS, 2019).
- **[Melting Pot](https://github.com/google-deepmind/meltingpot)**: A DeepMind suite of multi-agent reinforcement learning substrates and test scenarios for evaluating social generalization.

- **[SMACv2](https://github.com/oxwhirl/smacv2)**: Ellis et al. provide procedurally generated StarCraft II micromanagement scenarios for evaluating decentralized cooperative policies under partial observability (NeurIPS, 2023).
- **[SOTOPIA environment](https://github.com/sotopia-lab/sotopia)**: The open-ended role-play environment accompanying Zhou et al.'s SOTOPIA paper, with scenarios and evaluation tooling for language-agent social interactions (ICLR, 2024).

- **[Generative Agents (Smallville)](https://github.com/joonspk-research/generative_agents)**: The Stanford research codebase for generative agents that simulate human behavior in the Smallville environment.
- **[Concordia](https://github.com/google-deepmind/concordia)**: A DeepMind library for generative agent-based social simulation using a game-master pattern.
- **[JaxMARL](https://github.com/FLAIROx/JaxMARL)**: A JAX library of GPU-accelerated multi-agent reinforcement learning environments and baseline algorithms. Rutherford et al. describe the library in [NeurIPS, 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/5aee125f052c90e326dcf6f380df94f6-Abstract-Datasets_and_Benchmarks_Track.html).

- **[Google Research Football: A Novel Reinforcement Learning Environment](https://cdn.aaai.org/ojs/5878/5878-13-9103-1-10-20200513.pdf)**: Kurach et al. provide a football simulator with multiplayer and multi-agent support, full-game benchmarks, and simpler Football Academy scenarios (AAAI, 2020).
- **[The Neural MMO Platform for Massively Multiagent Research](https://arxiv.org/abs/2110.07594)**: Suarez, Du, Zhu, Mordatch, and Isola describe the 2021 MMO-inspired platform combining large agent populations, long horizons, open-ended tasks, and modular game systems (2021).
- **[POSGGym: a library for decision-theoretic planning and learning in partially observable, multi-agent environments](https://link.springer.com/article/10.1007/s10458-025-09716-6)**: Schwartz et al. introduce partially observable multi-agent environments with dynamics models and reference co-player policies for planning and reinforcement-learning evaluation (Autonomous Agents and Multi-Agent Systems, 2025).
- **[AgentSociety: Large-Scale Simulation of LLM-Driven Generative Agents Advances Understanding of Human Behaviors and Society](https://www.sciopen.com/article/10.26599/IF.2026.9710004)**: Piao et al. simulate large populations of language-model agents in social environments for experiments on collective behavior and policy interventions (iFuture, 2026, accepted article; [preprint](https://arxiv.org/abs/2502.08691)).
- **[How Well Can LLMs Negotiate? NegotiationArena Platform and Analysis](https://proceedings.mlr.press/v235/bianchi24a.html)**: Bianchi et al. introduce multi-turn ultimatum, trading, and price-negotiation games between language agents (ICML, 2024).
- **[MAgent2](https://github.com/Farama-Foundation/MAgent2)**: A Farama Foundation engine and reference environments for gridworld scenarios with very large numbers of agents.
- **[Eclipse SUMO](https://eclipse.dev/sumo/)**: An open-source microscopic traffic simulator for road vehicles, public transport, and pedestrians. Its TraCI interface supports external observation and control of vehicles and traffic lights for traffic-coordination experiments.
- **[Flow](https://flow-project.github.io/)**: A traffic-control framework with benchmark scenarios, custom scenario design, and integration between reinforcement-learning and traffic-microsimulation libraries. Experiments concern interactions among automated vehicles, human-driven vehicles, and infrastructure.
- **[ARGoS](https://www.argos-sim.info/)**: A modular, parallel simulator for heterogeneous robot swarms, with extensible robot, sensor, actuator, and communication components. It supports multiple physics engines within one simulation ([source code](https://github.com/ilpincy/argos3); [foundational paper](https://link.springer.com/article/10.1007/s11721-012-0072-5), Pinciroli et al., Swarm Intelligence, 2012).

- **[Crazyswarm2](https://imrclab.github.io/crazyswarm2/)**: A ROS 2 testbed for aerial robot teams using Bitcraze flight computers. Provides multi-robot flight commands, trajectory execution, and a simulation backend with the same ROS interface. Feature support varies by backend. It ports the original Crazyswarm to ROS 2. The original [Crazyswarm: A large nano-quadcopter swarm](https://whoenig.github.io/publications/2017_ICRA_Preiss_Hoenig.pdf), by James A. Preiss, Wolfgang Hönig, Gaurav S. Sukhatme, and Nora Ayanian, reports indoor experiments with up to 49 quadcopters, external motion capture, three radios, and onboard estimation, control, and trajectory processing (ICRA, 2017).
- **[RVO2 Library](https://github.com/snape/RVO2)**: An open-source C++ implementation of ORCA for two-dimensional multi-agent collision-avoidance simulation. Users specify static obstacles, agents, and preferred velocities, then advance the simulation step by step. Global navigation is supplied by the application.
- **[AgentVerse](https://github.com/OpenBMB/AgentVerse)**: A framework for deploying multiple LLM agents in task-solving and social-simulation environments.
- **[VirtualHome](https://github.com/xavierpuigf/virtualhome)**: A Python and Unity platform for simulating multi-agent household activities via programs.
- **[AI2-THOR](https://github.com/allenai/ai2thor)**: An open-source platform for embodied AI with interactive indoor scenes, visual observations, and navigation and object-manipulation actions. Its iTHOR environment supports tasks with multiple agents.
- **[RLCard: A Platform for Reinforcement Learning in Card Games](https://ijcai.org/proceedings/2020/764)**: Daochen Zha et al. provide unified card-game interfaces with configurable state representations, action encodings, and rewards, alongside baseline algorithms and visualization tools (IJCAI Demonstrations, 2020).
- **[AgentSims](https://github.com/py499372727/AgentSims)**: A sandbox infrastructure for evaluating LLM agents through task-based simulations in an interactive town environment.
- **[AI Town](https://github.com/a16z-infra/ai-town)**: A deployable starter kit for a virtual town where AI characters live, chat, and socialize.
- **[Empirica](https://docs.empirica.ly/)**: An open-source JavaScript framework for browser-based human-participant experiments, with synchronized group rounds and stages, treatment assignment, administration, and data export. Current v2 documentation lists the built-in bot system as missing. The earlier platform is described in [Empirica: a virtual lab for high-throughput macro-level experiments](https://link.springer.com/article/10.3758/s13428-020-01535-9), by Abdullah Almaatouq, Joshua Becker, James P. Houghton, Nicolas Paton, Duncan J. Watts, and Mark E. Whiting (Behavior Research Methods, 2021).
- **[oTree](https://www.otree.org/docs/en/latest/index.html)**: A Python framework for browser-based behavioral experiments and multiplayer economic games, with group matching, synchronized decisions, treatments, payoffs, and live interaction. Version 6.0 documents asynchronous external API calls for experiment-specific AI integration. The original platform is described in [oTree—An open-source platform for laboratory, online, and field experiments](https://www.sciencedirect.com/science/article/pii/S2214635016000101), by Daniel L. Chen, Martin Schonger, and Chris Wickens (Journal of Behavioral and Experimental Finance, 2016).
- **[z-Tree](https://www.ztree.uzh.ch/en.html)**: A client-server platform for human laboratory experiments in strategic games, public goods, and auctions, with group matching, payoff calculation, and chat. The experimenter runs z-Tree; participants run z-Leaf. Native applications require Windows 10 or later, and the license restricts use to academic research. Urs Fischbacher describes the original platform in [z-Tree: Zurich toolbox for ready-made economic experiments](https://link.springer.com/article/10.1007/s10683-006-9159-4) (Experimental Economics, 2007).
- **[NetLogo](https://www.netlogo.org/)**: An open-source agent-based modeling environment for simulating local interactions and collective patterns in natural and social systems, with a programmable modeling language and a library of example models.
- **[Repast](https://repast.github.io/)**: An open-source suite for agent-based modeling and simulation. Repast Simphony is a Java toolkit for workstations and small clusters; Repast HPC and Repast4Py support distributed simulations in C++ and Python, respectively.
- **[Mesa](https://mesa.readthedocs.io/stable/)**: An open-source Python framework for agent-based modeling, with agent and model management, spatial components, browser-based visualization, and data collection and analysis tools.
- **[MASON](https://people.cs.gmu.edu/~eclab/projects/mason/)**: An open-source Java toolkit for discrete-event agent-based simulation, with optional 2D and 3D visualization. Extensions include GeoMASON for GIS support and the experimental Distributed MASON for cluster and cloud deployment.
- **[GAMA](https://gama-platform.org/)**: An open-source platform for spatially explicit agent-based simulation, with the GAML modeling language, GIS data support, visualization, and tools for exploring model parameters.
- **[Agents.jl](https://juliadynamics.github.io/Agents.jl/stable/)**: An open-source Julia framework for agent-based simulation on graphs, grids, continuous spaces, and OpenStreetMap networks. It includes event-queue simulation, data collection, batch runs, and optional Makie visualization. The documentation demonstrates integration with DifferentialEquations.jl.
- **[FLAME GPU 2](https://github.com/FLAMEGPU/FLAMEGPU2)**: An open-source framework for GPU-accelerated agent-based simulation, with C++ and Python interfaces, agent functions, and message-based interactions. Python requires a compatible NVIDIA GPU and CUDA tooling; limited AMD/ROCm support is available for C++ on Linux.

- **[Menge](https://github.com/MengeCrowdSim/Menge)**: A modular crowd simulator with replaceable components for spatial queries, global path planning, local collision avoidance, and pedestrian behavior. Scene and behavior specifications configure simulations. Its plug-in interface supports new models ([foundational paper](https://collective-dynamics.eu/index.php/cod/article/view/A1), Sean Curtis, Andrew Best, and Dinesh Manocha, Collective Dynamics, 2016).

- **[Alchemist](https://alchemistsimulator.github.io/)**: A simulator for spatially distributed systems, with configurable nodes, communication networks, and environments. It supports aggregate-programming experiments through Protelis and ScaFi integrations.

- **[Hanabi Learning Environment](https://github.com/google-deepmind/hanabi-learning-environment)**: A DeepMind research platform for the cooperative card game Hanabi, used as a benchmark for multi-agent coordination under imperfect information.

- **[Welfare Diplomacy](https://arxiv.org/abs/2310.08901)**: A general-sum variant of Diplomacy and open-source engine designed to benchmark and incentivize cooperative capabilities in language-model agents.

- **[GovSim / Cooperate or Collapse](https://arxiv.org/abs/2404.16698)**: A simulation platform and paper studying whether societies of LLM agents can sustainably manage shared common-pool resources.

## Benchmarks & evaluation

- **[MultiAgentBench / MARBLE](https://github.com/ulab-uiuc/MARBLE)**: An ACL 2025 benchmark and framework that evaluates the collaboration and competition of LLM agents across coordination topologies using milestone-based metrics.

- **[REALM-Bench](https://github.com/genglongling/REALM-Bench)**: A benchmark for evaluating multi-agent systems on real-world, dynamic planning and scheduling tasks across multiple agent frameworks.

- **[PARTNR: A Benchmark for Planning and Reasoning in Embodied Multi-agent Tasks](https://proceedings.iclr.cc/paper_files/paper/2025/hash/a3cf318fbeec1126da21e9185ae9908c-Abstract-Conference.html)**: Chang et al. evaluate household human–robot collaboration through 100,000 simulated tasks with spatial, temporal, and heterogeneous capability constraints (ICLR, 2025).

- **[LLM-Coordination: Evaluating and Analyzing Multi-agent Coordination Abilities in Large Language Models](https://aclanthology.org/2025.findings-naacl.448/)**: Agashe et al. evaluate agent behavior in four pure coordination games and use 198 questions to examine environment comprehension, partner reasoning, and joint planning (Findings of NAACL, 2025).

- **[SILO-BENCH: A Scalable Environment for Evaluating Distributed Coordination in Multi-Agent LLM Systems](https://aclanthology.org/2026.acl-long.1354/)**: Zhang et al. evaluate role-free collaboration under distributed information through 30 algorithmic tasks with exact answers and three levels of communication complexity (ACL, 2026).

- **[PAC-BENCH: Evaluating Multi-Agent Collaboration under Privacy Constraints](https://aclanthology.org/2026.findings-acl.1552/)**: Park et al. evaluate multi-agent collaboration under privacy constraints and analyze coordination failures involving disclosure, abstraction, and unsupported information (Findings of ACL, 2026).

- **[LLM Agents for Coordinating Multi-User Information Gathering](https://aclanthology.org/2025.findings-acl.916/)**: Jhamtani, Andreas, and Van Durme introduce PeopleJoin, which evaluates teammate discovery, information gathering, and answer synthesis across synthetic organizations (Findings of ACL, 2025).

- **[CooperBench: Why Coding Agents Cannot be Your Teammates Yet](https://arxiv.org/abs/2601.13295)**: Khatua et al. evaluate coordination between coding agents assigned separate features that may conflict, using repository tasks with expert-written tests (2026).

- **[Inspect](https://inspect.aisi.org.uk/)**: An open-source evaluation framework from the UK AI Security Institute providing composable datasets, agents, tools, and scorers for LLM and agentic evaluations. Its [log viewer](https://github.com/UKGovernmentBEIS/inspect_ai) supports inspection of agent and evaluation transcripts.

- **[ControlArena](https://github.com/UKGovernmentBEIS/control-arena)**: A library from the UK AI Security Institute and Redwood Research for running AI control experiments across settings, model organisms, and protocols, built on Inspect.

- **[AgentBench](https://github.com/THUDM/AgentBench)**: An ICLR 2024 benchmark that evaluates LLMs as autonomous agents across eight distinct interactive environments.

- **[AgentBoard](https://github.com/hkust-nlp/AgentBoard)**: A NeurIPS 2024 benchmark and analytical evaluation board for multi-turn LLM agents, reporting fine-grained progress metrics across nine tasks.

- **[AgentGym](https://github.com/WooooDyy/AgentGym)**: A framework and benchmark suite for evaluating and evolving LLM-based agents across 14 diverse interactive environments in a unified format.

- **[τ-bench](https://github.com/sierra-research/tau2-bench)**: Sierra’s simulation framework for evaluating customer-service agents through tool use and conversations with simulated users. Version 2.0 supports text and voice evaluation across six languages in airline, retail, and telecom tasks. Additional domains include banking knowledge and entity capture. Versions 2.0 and 1.x use different evaluation inputs and separate leaderboards.

- **[GAIA](https://huggingface.co/spaces/gaia-benchmark/leaderboard)**: A benchmark of real-world questions for general AI assistants requiring reasoning, multimodal understanding, web browsing, and tool use, with a public Hugging Face leaderboard.

- **[SWE-bench](https://www.swebench.com/)**: A benchmark that tasks agents with resolving real-world GitHub issues by generating patches verified through unit tests.

- **[BrowserGym](https://github.com/ServiceNow/BrowserGym)**: A Gym environment from ServiceNow for web-task automation that unifies benchmarks such as MiniWoB, WebArena, and WorkArena.

- **[TERMS-Bench: Diagnosing LLM Negotiation Agents Beyond Deal Rate](https://arxiv.org/abs/2605.13909)**: Zhang et al. evaluate 13 LLM agents in bilateral price negotiations against a fixed, history-reactive stochastic counterpart. Programmatic metrics separately assess terminal value, agreement calibration, opponent modelling, and protocol compliance. Oracle references are specific to the simulator’s prior, counterpart policy, horizon, and utility function (2026 preprint; revised June 2026; [project](https://terms-bench.github.io/)).

- **[Collab-Overcooked: Benchmarking and Evaluating Large Language Models as Collaborative Agents](https://aclanthology.org/2025.emnlp-main.249/)**: Sun et al. evaluate communication and adaptation during collaborative task execution in an Overcooked environment (EMNLP, 2025).

- **[Seeing the Whole Elephant: A Benchmark for Failure Attribution in LLM-based Multi-Agent Systems](https://aclanthology.org/2026.acl-long.912/)**: Chen et al. introduce TraceElephant to evaluate failure attribution using complete execution traces, including agent inputs and context (ACL, 2026).

- **[WebArena](https://github.com/web-arena-x/webarena)**: A self-hostable, realistic web environment with 812 long-horizon tasks for building and evaluating autonomous web agents.

- **[Multi-Agent Pathfinding: Definitions, Variants, and Benchmarks](https://cdn.aaai.org/ojs/18510/18510-77-22026-1-2-20210717.pdf)**: Stern et al. define common multi-agent pathfinding assumptions, objectives, and conflicts and introduce grid-based benchmark problems (SoCS, 2019).

- **[TeamBench: Evaluating Agent Coordination under Enforced Role Separation](https://arxiv.org/abs/2605.07073)**: Kim et al. evaluate coordination under operating system-enforced separation of Planner, Executor, and Verifier roles (2026 preprint).

- **[AsynCodeBench: Benchmarking Collaboration of Asynchronous Multi-Agent Systems in Software Engineering](https://arxiv.org/abs/2609.32662)**: Zhang et al. measure whether and when cross-agent coding dependencies are satisfied through executable checks across 19 repository tasks (2026 preprint).

- **[The Collaboration Gap: Exploration and Benchmarking of Open-World Agentic Cooperation](https://proceedings.colm.cc/paper_files/paper/2026/hash/42806406dd99e30c3796bc98b2670fa2-Abstract-Conference.html)**: Davidson et al. evaluate natural-language cooperation between homogeneous and heterogeneous agent pairs in maze tasks without prescribed communication formats (COLM, 2026 pre-proceedings).

- **[VIKI-R: Coordinating Embodied Multi-Agent Cooperation via Reinforcement Learning](https://proceedings.neurips.cc/paper_files/paper/2025/hash/ab16cc8f472cf94b282dbff7b99f5f8e-Abstract-Datasets_and_Benchmarks_Track.html)**: Kang et al. introduce VIKI-Bench for visually grounded cooperation across robot embodiments. They evaluate agent activation, task planning, and trajectory perception (NeurIPS, 2025).

- **[MACRO: A Benchmark for Clarification-Aware Multi-Agent Orchestration](https://aclanthology.org/2026.emnlp-main.2061/)**: Li et al. evaluate clarification, routing, and dependent-subtask coordination in travel requests using process-level milestones and standardized sub-agent interfaces (EMNLP, 2026).

- **[The Evaluation Substrate Matters: Benchmarking Multi-Agent Serving Substrates](https://arxiv.org/abs/2611.28671)**: Zheng et al. introduce MASSys to compare the same agent workloads across serving environments and loads using evidence on task quality, delivery, latency, cost, and failures (2026 preprint).

- **[MLAgentBench](https://github.com/snap-stanford/MLAgentBench)**: A benchmark of end-to-end machine-learning experimentation tasks for evaluating language agents as AI research agents.

- **[Mava](https://github.com/instadeepai/Mava)**: InstaDeep’s JAX research codebase provides multi-agent reinforcement-learning implementations, configurable experiments, environment wrappers, and experiment logging.

- **[RLlib](https://docs.ray.io/en/latest/rllib/multi-agent-envs.html)**: Ray’s reinforcement-learning library supports multi-agent environments with simultaneous or turn-based actions, configurable agent-to-policy mapping, and shared policies. It provides wrappers for PettingZoo and OpenSpiel.

- **[ParaCook: On Time-Efficient Planning for Multi-Agent Systems](https://aclanthology.org/2026.findings-acl.1378/)**: Zhang et al. evaluate time-efficient parallel planning through cooking tasks with simplified actions and adjustable coordination complexity (Findings of ACL, 2026).

- **[The Price of Thought: A Multilingual Analysis of Reasoning, Performance, and Cost of Negotiation in Large Language Models](https://aclanthology.org/2026.findings-eacl.27/)**: Hakimov et al. compare negotiation performance, computational cost, and reasoning-language consistency across three languages and three dialogue games (Findings of EACL, 2026).
## Observability & trace tooling

- **[OpenTelemetry GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai)**: Semantic conventions under OpenTelemetry defining attributes, spans, metrics, and events for generative AI and agent telemetry.
- **[LangSmith](https://www.langchain.com/langsmith)**: Framework-agnostic SaaS platform from LangChain for tracing, evaluating, and monitoring LLM and agent applications.
- **[Langfuse](https://github.com/langfuse/langfuse)**: Open-source (self-hostable) LLM engineering platform offering tracing, evaluation, prompt management, and datasets, with OpenTelemetry integration.
- **[AgentOps](https://github.com/AgentOps-AI/agentops)**: Open-source Python SDK for monitoring AI agents, with session replay, LLM cost tracking, and integrations for CrewAI, AG2 (formerly AutoGen), LangChain, and the OpenAI Agents SDK.
- **[Arize Phoenix](https://github.com/Arize-ai/phoenix)**: AI observability and evaluation tool under Elastic License 2.0, with native OpenTelemetry support for tracing LLM and agent applications.
- **[AgentSight](https://github.com/eunomia-bpf/agentsight)**: MIT-licensed observability tool combining native agent-session analysis with eBPF tracing of model traffic, processes, files, and system activity. It provides timelines, process trees, and saved-session reports. System-level eBPF capture requires a supported Linux host and tracing privileges.
- **[OpenInference](https://github.com/Arize-ai/openinference)**: Specification and instrumentation libraries from Arize that complement OpenTelemetry to standardize tracing of AI applications.
- **[Weights & Biases Weave](https://github.com/wandb/weave)**: Open-source toolkit from Weights & Biases for logging, tracing, and evaluating LLM application inputs, outputs, and calls.
- **[Transluce Docent](https://docent.transluce.org)**: Tool from Transluce for searching, clustering, and analyzing long agent transcripts to surface behaviors and failures.
- **[OpenLLMetry (Traceloop)](https://github.com/traceloop/openllmetry)**: Open-source set of OpenTelemetry-based extensions, maintained by Traceloop, for instrumenting GenAI and LLM applications.
- **[Pydantic Logfire](https://github.com/pydantic/logfire)**: Observability platform built on OpenTelemetry by the Pydantic team, with features for tracing LLM calls and agent behavior.
- **[Helicone](https://github.com/Helicone/helicone)**: Open-source AI gateway and LLM observability platform with trace and session inspection, cost tracking, and latency monitoring.
- **[Langtrace](https://github.com/Scale3-Labs/langtrace)**: Open-source, OpenTelemetry-based observability tool providing tracing, evaluations, and metrics for LLMs, frameworks, and vector databases.

## Cooperative AI, coordination & game theory

- **[Cooperative AI: machines must learn to find common ground (Nature 2021)](https://doi.org/10.1038/d41586-021-01170-0)**: A Nature comment by Dafoe and colleagues arguing that AI research should be reconceived to address problems of cooperation.

- **[Non-Cooperative Games](https://cs.uwaterloo.ca/~klarson/teaching/F04-886/papers/nash51.pdf)**: John Nash defines equilibrium for finite non-cooperative games and proves its existence (1951).

- **[Stochastic Games](https://bpb-us-w2.wpmucdn.com/sites.umassd.edu/dist/1/1807/files/2026/02/Stochastic-games-Shapley.pdf)**: Lloyd S. Shapley introduces games with jointly controlled probabilistic state transitions and establishes stationary optimal strategies for finite two-player zero-sum games with a positive stopping probability (PNAS, 1953).

- **[Games with Incomplete Information Played by “Bayesian” Players, I–III. Part I. The Basic Model](https://gamef21.classes.ryansafner.com/readings/Harsanyi-1967.pdf)**: John C. Harsanyi models uncertainty about other players’ payoffs and information through player types and probabilistic beliefs (Management Science, 1967).

- **[Subjectivity and Correlation in Randomized Strategies](https://cris.huji.ac.il/en/publications/subjectivity-and-correlation-in-randomized-strategies/)**: Robert J. Aumann introduces correlated equilibrium, in which agents can condition decisions on correlated signals (1974).

- **[A Simple Adaptive Procedure Leading to Correlated Equilibrium](https://ma.huji.ac.il/hart/papers/adapt.pdf)**: Hart and Mas-Colell introduce regret matching and prove convergence of empirical play to the correlated-equilibrium set under their finite-game assumptions (2000).

- **[Teamwork](https://www.sri.com/publication/teamwork/)**: Cohen and Levesque formalize shared commitments and mental states in teamwork, including communication about failures and misunderstandings (1991).

- **[Collaborative plans for complex group action](https://jmvidal.cse.sc.edu/library/grosz96a.pdf)**: Grosz and Kraus develop SharedPlans for coordinating complex activities with partial plans, commitments, and delegated actions (1996).

- **[libMultiRobotPlanning](https://github.com/whoenig/libMultiRobotPlanning)**: Wolfgang Hönig’s templated C++14 library for multi-robot path planning and task assignment. Includes CBS, ECBS, joint task-assignment variants, and prioritized planning examples using SIPP. The README documents testing on Ubuntu 16.04; compatibility with current toolchains requires checking.

- **[Pabutools](https://comsoc-community.github.io/pabutools/index.html)**: Python tools for budget-constrained project allocation, with participatory-budgeting voting rules, outcome analysis, and support for Pabulib data.

- **[abcvoting](https://abcvoting.readthedocs.io/en/stable/index.html)**: A Python library for approval-based committee voting, with functions for computing winning committees and checking properties of a specified committee.

- **[Preferential Voting Tools (pref_voting)](https://pref-voting.readthedocs.io/en/latest/)**: Python tools for studying preferential, graded, and cardinal voting methods, generating election profiles, and examining axiom violations.

- **[TweetyProject](https://tweetyproject.org/)**: A collection of Java libraries for knowledge representation and reasoning, including formal argumentation, belief revision, preference aggregation, and simulation of agents and dialogues.

- **[fairpyx](https://github.com/ariel-research/fairpyx)**: A Python library of fair-allocation algorithms, emphasizing course allocation with agent valuations, capacities, and conflicts. Documentation includes examples for comparing algorithms and tracing their execution.

- **[CICERO](https://ai.meta.com/research/cicero/)**: Meta AI's agent for the game Diplomacy that combines a language model with strategic reasoning to negotiate with human players.

- **[The Evolution of Cooperation](https://websites.umich.edu/axe/research/Axelrod%20and%20Hamilton%20EC%201981.pdf)**: Axelrod and Hamilton study conditions for reciprocal cooperation through iterated prisoner’s-dilemma strategies and evolutionary analysis (Science, 1981).

- **[The Evolution of Reciprocal Altruism](https://www.journals.uchicago.edu/doi/10.1086/406755)**: Robert L. Trivers proposes a natural-selection model of reciprocal altruism and selection against nonreciprocators. He discusses cleaning symbioses, bird warning cries, and human reciprocity. This is biological evolutionary theory (The Quarterly Review of Biology, 1971; publisher abstract).

- **[Incentives in Teams](https://ranger.uta.edu/~weems/NOTES6319/PAPERSTWO/groves.pdf)**: Theodore Groves derives compensation rules supporting accurate reporting and organizationally optimal decisions under specified optimal-strategy conditions. His conglomerate model has independent environmental states, additive organizational payoffs, communication through a central head, and managers maximizing expected payoffs plus compensation (Econometrica, 1973).

- **[Optimal Auction Design](https://pubsonline.informs.org/doi/10.1287/moor.6.1.58)**: Roger B. Myerson derives seller-optimal single-object auctions in a main model with risk-neutral participants and independent value estimates. In the private-values special case, allocation maximizes virtual surplus, with ironing for irregular distributions, subject to Bayesian incentive compatibility and individual rationality (Mathematics of Operations Research, 1981; [published-paper scan](https://www.math.utoronto.ca/mccann/assignments/477/Myerson81.pdf)).

- **[Potential Games](https://old.corelab.ntua.gr/courses/gametheory/old/1011/material/potentialgames.pdf)**: Monderer and Shapley characterize games whose unilateral payoff changes correspond to changes in a potential function, with equilibrium and improvement-path properties tied to that structure (1996).

- **[A Difficulty in the Concept of Social Welfare](https://www.journals.uchicago.edu/doi/abs/10.1086/256963?journalCode=jpe)**: Kenneth J. Arrow establishes limits on aggregating individual rankings into a collective preference under specified conditions (1950).

- **[Coalition Formation among Bounded Rational Agents](https://ijcai.org/proceedings/1995/87)**: Sandholm and Lesser model coalition formation when computation has a cost and analyze how algorithm performance affects coalition value and stability (IJCAI, 1995).

- **[Five Rules for the Evolution of Cooperation](https://pmc.ncbi.nlm.nih.gov/articles/PMC3279745/)**: Martin A. Nowak synthesizes kin selection, direct reciprocity, indirect reciprocity, network reciprocity, and group selection through model-specific cooperation conditions (Science, 2006).

- **[Groups of diverse problem solvers can outperform groups of high-ability problem solvers](https://pmc.ncbi.nlm.nih.gov/articles/PMC528939/)**: Hong and Page model how complementary representations and search heuristics can improve team problem solving under stated mathematical assumptions (PNAS, 2004).

- **[Evidence for a Collective Intelligence Factor in the Performance of Human Groups](https://www.chabris.com/Woolley2010a.pdf)**: Woolley et al. study human-group performance across diverse tasks and its relationship to interaction patterns. Transfer of these findings to AI teams is unverified (Science, 2010).

- **[Human Computation](https://www.sigecom.org/exchanges/volume_10/3/LAW.pdf)**: Law and von Ahn survey task allocation, incentives, output aggregation, and joint human–machine problem solving; the link is their book announcement (2011).

## Safety, security & failure modes

- **[Multi-Agent Risks from Advanced AI](https://arxiv.org/abs/2502.14143)**: Hammond et al. present a taxonomy of risks arising from interactions among advanced AI agents and a research agenda for addressing them (Cooperative AI Foundation Technical Report 1, 2025).

- **[Why Do Multi-Agent LLM Systems Fail? (MAST)](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b1041e52d3be19f0a9bc491657488e4a-Abstract-Datasets_and_Benchmarks_Track.html)**: Cemri et al. develop a 14-mode failure taxonomy from human review of execution traces. Categories cover system design, inter-agent misalignment, and task verification. They extend annotation across seven frameworks with an LLM pipeline to construct MAST-Data (NeurIPS Datasets and Benchmarks, 2025). [Code and annotated traces](https://github.com/multi-agent-systems-failure-taxonomy/MAST) accompany the paper.
- **[Open Challenges in Multi-Agent Security: Towards Secure Systems of Interacting AI Agents](https://arxiv.org/abs/2505.02077)**: Schroeder de Witt et al. define multi-agent security as a field and present a threat taxonomy and research agenda for securing networks of interacting AI agents (2025 preprint; revised 2026).

- **[Multi-Agent Systems Execute Arbitrary Malicious Code](https://arxiv.org/abs/2503.12188)**: Triedman, Jha, and Shmatikov demonstrate control-flow hijacking through untrusted content in tested multi-agent frameworks, including code execution and data exfiltration (2025).

- **[On the Resilience of LLM-Based Multi-Agent Collaboration with Faulty Agents](https://proceedings.mlr.press/v267/huang25ay.html)**: Huang et al. inject faulty agent responses to compare collaboration structures and evaluate challenge and inspection mechanisms across four tasks (ICML, 2025).
- **[Among Us: Measuring and Mitigating Malicious Contributions in Model Collaboration Systems](https://aclanthology.org/2026.acl-long.725/)**: Yang et al. evaluate malicious model contributions across four collaboration settings and ten datasets, then test supervisory mitigation strategies (ACL, 2026).
- **[Secret Collusion among AI Agents: Multi-Agent Deception via Steganography](https://proceedings.neurips.cc/paper_files/paper/2024/hash/861f7dad098aec1c3560fb7add468d41-Abstract-Conference.html)**: Motwani et al. formalize covert coordination through steganographic communication and study limitations of oversight countermeasures (NeurIPS, 2024).

- **[Delegated Misalignment: How Multi-Agent Structures Amplify LLM Safety Risks](https://aclanthology.org/2026.emnlp-main.398/)**: Ying et al. compare single-agent and delegated execution across six models and 49 hazardous tasks. They examine how principal and subordinate roles affect harmful behavior (EMNLP, 2026).
- **[TAMAS: Benchmarking Adversarial Risks in Multi-Agent LLM Systems](https://aclanthology.org/2026.acl-long.1442/)**: Kavathekar et al. evaluate adversarial attacks and benign task performance across AutoGen and CrewAI configurations (ACL, 2026).
- **[A2ASecBench: A Protocol-Aware Security Benchmark for Agent-to-Agent Multi-Agent Systems](https://safo-lab.github.io/A2ASecBench/)**: Li et al. evaluate attacks on agent discovery, task handling, and artifact exchange in A2A systems alongside benign tasks (ICLR, 2026).

- **[ConVerse: Benchmarking Contextual Safety in Agent-to-Agent Conversations](https://aclanthology.org/2026.findings-eacl.170/)**: Gomaa, Salem, and Abdelnabi evaluate privacy leakage and security failures in multi-turn conversations between personal assistants and external service agents (Findings of EACL, 2026).
- **[The Best-Laid SCHEMEs: Coordinated Sabotage and Monitoring in Multi-Agent Systems](https://arxiv.org/abs/2605.29178)**: Radev, Haas, Arnav, and Bernabeu-Pérez introduce SCHEME, a benchmark pairing legitimate coding tasks with instructed malicious side tasks requiring coordination among agents (2026).
- **[ORBIT: A Framework for Multi-Agent Safety and Security Evaluations](https://arxiv.org/abs/2609.33102)**: Hagag, Anderson, Chakraborty, and Schroeder de Witt introduce an Inspect-based framework for comparing attacks, defenses, and multi-agent architectures across several scenario families (2026 preprint).
- **[Artificial Intelligence, Algorithmic Pricing, and Collusion](https://doi.org/10.1257/aer.20190623)**: Emilio Calvano, Giacomo Calzolari, Vincenzo Denicolò, and Sergio Pastorello study Q-learning pricing agents in a simulated repeated-price oligopoly model. The agents learn supracompetitive pricing strategies without communicating in the tested settings (American Economic Review, 2020).
- **[Algorithmic Collusion by Large Language Models](https://arxiv.org/abs/2404.00806)**: Sara Fish, Yannai A. Gonczarowski, and Ran I. Shorrer study LLM pricing agents in oligopoly and auction experiments. They report supracompetitive prices, with outcomes sensitive to prompt wording (EC, 2026; 2024 preprint revised 2026).
- **[AgentDojo](https://github.com/ethz-spylab/agentdojo)**: A dynamic benchmark environment for evaluating prompt-injection attacks and defenses against tool-using LLM agents.
- **[PRISM-games](https://www.prismmodelchecker.org/games/)**: An extension of PRISM for verification and strategy synthesis in turn-based, concurrent, and probabilistic timed multiplayer games. Supported specifications include probability, reward, multi-objective, and equilibrium properties, with restrictions specific to each model and objective. Results apply to supplied formal game models.
- **[SMCDEL](https://github.com/jrclogic/SMCDEL)**: A Haskell symbolic model checker for dynamic epistemic logic using decision diagrams. Its executables support S5 knowledge structures and public announcements; the library supports K and more complex models and updates.
- **[PDKB Planning](https://github.com/QuMuLab/pdkb-planning)**: Python research implementation for compiling restricted multi-agent epistemic-planning problems into classical planning. Includes belief-base utilities, plan generation and assessment, and example domains. The model uses bounded belief depth and disjunction-free beliefs.
- **[Implicit Coordination Planner](https://github.com/Zeltex/Implicit_Coordination)**: A C++ research planner for implicit coordination through DEL perspective shifts, AND-OR search, and epistemic-state contraction. Includes example domains and benchmark runners. The `kr_2021` branch preserves the paper implementation; `master` contains subsequent changes.
- **[STV2 — StraTegic Verifier](https://github.com/blackbat13/stv_v2)**: A research prototype for checking strategic abilities and synthesizing strategies in formal multi-agent models. It supports alternating-time temporal logic specifications, fixpoint approximation, and partial-order model reductions. Approximate checks can remain inconclusive.
- **[OWASP Top 10 for Agentic Applications (2026)](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)**: A ranked list of the most critical security risks for autonomous, tool-using AI agents, produced by the OWASP GenAI Security Project.
- **[OWASP Agentic AI: Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)**: The OWASP GenAI Security Project's threat-model reference cataloguing security risks and mitigations for agentic AI systems.

## Datasets

- **[DealOrNoDeal](https://github.com/facebookresearch/end-to-end-negotiator)**: Lewis et al. release negotiation dialogues involving item allocation and private agent rewards, accompanying *[Deal or No Deal? End-to-End Learning for Negotiation Dialogues](https://aclanthology.org/D17-1259.pdf)* (EMNLP, 2017).
- **[MutualFriends](https://stanfordnlp.github.io/cocoa/)**: He, Balakrishnan, Eric, and Liang release human–human dialogues in which participants exchange information from separate knowledge bases to identify a mutual friend (ACL, 2017).
- **[CraigslistBargain](https://huggingface.co/datasets/stanfordnlp/craigslist_bargains)**: He, Chen, Balakrishnan, and Liang release buyer–seller dialogues for studying strategic bargaining over products described in Craigslist listings (EMNLP, 2018).

- **[PrefLib](https://www.preflib.org/)**: A library of preference datasets in standardized formats for computational social choice and related research, with Python tools for reading and analyzing instances.
- **[Pabulib](https://pabulib.org/)**: A library of participatory-budgeting data in a common `.pb` format. Instances include budgets, project costs, and votes; the format supports approval, ordinal, cumulative, and scoring ballots.

- **[DICES Dataset: Diversity in Conversational AI Evaluation for Safety](https://proceedings.neurips.cc/paper_files/paper/2023/hash/a74b697bce4cac6c91896372abaa8863-Abstract-Datasets_and_Benchmarks.html)**: Aroyo et al. release human safety judgments for two sets of adversarial chatbot conversations, with individual ratings and rater demographics for studying disagreement and aggregation. Conversation samples and demographic categories are limited (NeurIPS, 2023; adjacent human feedback dataset).

- **[Orca-AgentInstruct-1M](https://huggingface.co/datasets/microsoft/orca-agentinstruct-1M-v1)**: Microsoft dataset of 1 million synthetic instruction pairs generated by the AgentInstruct multi-agent workflow, covering skills including reading comprehension and coding.
- **[ToolACE](https://huggingface.co/datasets/Team-ACE/ToolACE)**: Tool-learning dataset generated by a multi-agent pipeline over a pool of 26,507 APIs, covering single, parallel, dependent, and multi-turn function calls.
- **[APIGen-MT-5k](https://huggingface.co/datasets/Salesforce/APIGen-MT-5k)**: Salesforce dataset of 5,000 synthetic multi-turn agent trajectories produced via simulated agent-human interplay.
- **[ToolBench](https://github.com/OpenBMB/ToolBench)**: Open-source instruction-tuning dataset and platform for tool learning, built from 16,000+ real-world RapidAPI APIs with single- and multi-tool scenarios.
- **[Berkeley Function-Calling Leaderboard](https://huggingface.co/datasets/gorilla-llm/Berkeley-Function-Calling-Leaderboard)**: UC Berkeley Gorilla project's question-and-function-documentation dataset used to evaluate LLM function-calling across multiple categories.
- **[AgentInstruct (THUDM)](https://huggingface.co/datasets/THUDM/AgentInstruct)**: Dataset of 1,866 multi-turn agent interaction trajectories across six tasks, used to train the AgentLM models.
- **[xLAM function-calling 60k](https://huggingface.co/datasets/Salesforce/xlam-function-calling-60k)**: Salesforce dataset of 60,000 verified function-calling examples generated by the APIGen pipeline across 3,673 executable APIs.
- **[Hermes Function-Calling V1](https://huggingface.co/datasets/NousResearch/hermes-function-calling-v1)**: Nous Research dataset of single- and multi-turn function-calling and structured JSON output samples in ShareGPT format.
- **[Glaive function-calling v2](https://huggingface.co/datasets/glaiveai/glaive-function-calling-v2)**: Dataset of roughly 113,000 samples for training models on function-calling tasks, including no-call, single-call, and multi-call examples.

## Key papers

Start with the five papers in each area below. The linked catalogs provide the full references, including specialist work, recent preprints, and adjacent background.

### Agent foundations and architectures

- **[Agent-Oriented Programming](https://cse-robotics.engr.tamu.edu/dshell/cs631/papers/shoham93agent.pdf)**: Yoav Shoham defines agent programs through formally represented beliefs, decisions, capabilities, obligations, and typed communication, with an implemented interpreter (1993).

- **[BDI Agents: From Theory to Practice](https://cdn.aaai.org/ICMAS/1995/ICMAS95-042.pdf)**: Rao and Georgeff connect belief–desire–intention theory with practical agent implementations and an air-traffic-management application (ICMAS, 1995).

- **[Towards Flexible Teamwork](https://arxiv.org/abs/cs/9709101)**: Milind Tambe introduces STEAM, an implemented teamwork model with team monitoring, reorganization, and selective communication (JAIR, 1997).

- **[Ad Hoc Autonomous Agent Teams: Collaboration without Pre-Coordination](https://www.cs.utexas.edu/~pstone/Papers/bib2html/b2hd-AAAI10-adhoc.html)**: Peter Stone, Gal A. Kaminka, Sarit Kraus, and Jeffrey S. Rosenschein define cooperation with previously unfamiliar teammates without jointly designed strategies. The paper proposes an evaluation paradigm and research challenge for ad hoc teamwork (AAAI, 2010).

- **[Intention Is Choice with Commitment](https://cs.stanford.edu/~epacuit/classes/lori-spr09/cohenlevesque-intention-aij90.pdf)**: Cohen and Levesque formalize relationships among beliefs, goals, actions, and persistent commitments, including conditions for abandoning intentions (1990).

[Full agent foundations and architectures catalog](papers/foundations.md#agent-foundations-and-architectures).

### Planning, task allocation, and constraints

- **[The Contract Net Protocol: High-Level Communication and Control in a Distributed Problem Solver](https://reidgsmith.com/The_Contract_Net_Protocol_Dec-1980.pdf)**: Reid G. Smith describes task allocation through announcements, bids, and awards among distributed problem solvers (1980).

- **[Using Partial Global Plans to Coordinate Distributed Problem Solvers](https://ijcai.org/proceedings/1987/183)**: Durfee and Lesser coordinate distributed problem solvers through selectively exchanged local-plan summaries (IJCAI, 1987).

- **[Cooperative Multi-Agent Planning: A Survey](https://arxiv.org/abs/1711.09057)**: Torreño et al. survey deterministic cooperative planning and classify solvers by agent distribution, plan synthesis, communication, heuristics, and privacy. Their comparison emphasizes the 2015 CoDMAP competition (ACM Computing Surveys, 2017; author manuscript).

- **[The Complexity of Decentralized Control of Markov Decision Processes](https://people.cs.umass.edu/~immerman/pub/bgiz.pdf)**: Bernstein, Givan, Immerman, and Zilberstein establish computational complexity limits for decentralized multi-agent decision-making under partial information (2002).

- **[The Distributed Constraint Satisfaction Problem: Formalization and Algorithms](https://jmvidal.cse.sc.edu/library/yokoo98a.pdf)**: Yokoo, Durfee, Ishida, and Kuwabara formalize distributed constraint satisfaction and develop asynchronous backtracking and weak-commitment search for coordinating consistent agent decisions (1998).

[Full planning, task allocation, and constraints catalog](papers/foundations.md#planning-task-allocation-and-constraints).

### Distributed systems and consensus

- **[Time, Clocks, and the Ordering of Events in a Distributed System](https://lamport.azurewebsites.net/pubs/time-clocks.pdf)**: Leslie Lamport defines causal event ordering and logical clocks for coordinating message-passing processes (Communications of the ACM, 1978).

- **[Impossibility of Distributed Consensus with One Faulty Process](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf)**: Fischer, Lynch, and Paterson prove that deterministic consensus cannot guarantee termination in a fully asynchronous system with reliable messages and even one possible process crash (JACM, 1985).

- **[The Byzantine Generals Problem](https://lamport.azurewebsites.net/pubs/byz.pdf)**: Lamport, Shostak, and Pease establish agreement protocols and fault-tolerance limits when participants may send conflicting information, under specified communication and authentication assumptions (1982).

- **[In Search of an Understandable Consensus Algorithm](https://www.usenix.org/conference/atc14/technical-sessions/presentation/ongaro)**: Diego Ongaro and John Ousterhout introduce Raft, a replicated-log consensus algorithm organized around leader election, log replication, and safety. Membership changes use overlapping majorities (USENIX ATC, 2014).

- **[Practical Byzantine Fault Tolerance](https://www.usenix.org/conference/osdi-99/practical-byzantine-fault-tolerance)**: Miguel Castro and Barbara Liskov develop Byzantine-fault-tolerant state-machine replication and evaluate a replicated NFS service. The model requires deterministic service behavior, cryptographic assumptions, and at most f faulty replicas among 3f+1; liveness also requires a delay condition (OSDI, 1999).

[Full distributed systems and consensus catalog](papers/foundations.md#distributed-systems-and-consensus).

### Game theory, mechanisms, and learning dynamics

- **[Regret Minimization in Games with Incomplete Information](https://proceedings.neurips.cc/paper_files/paper/2007/hash/08d98638c6fcd194a4b1e6992063e944-Abstract.html)**: Martin Zinkevich, Michael Johanson, Michael Bowling, and Carmelo Piccione introduce counterfactual regret minimization for extensive-form games with incomplete information. They demonstrate the method on large poker abstractions (NIPS, 2007; proceedings, 2008).

- **[Adaptive Game Playing Using Multiplicative Weights](https://www.schapire.net/papers/FreundScYY.pdf)**: Yoav Freund and Robert E. Schapire analyze multiplicative-weight learning in finite repeated matrix games, with finite-time loss bounds relative to the best fixed strategy. The model assumes bounded losses and observation of every available action’s loss each round (Games and Economic Behavior, 1999).

- **[Correlated Equilibrium as an Expression of Bayesian Rationality](https://ranger.uta.edu/~weems/NOTES6319/PAPERSTWO/aumann.corrEq.pdf)**: Robert J. Aumann derives correlated equilibrium from Bayesian payoff maximization in a finite information model with a common prior. Each player knows its own action and maximizes conditional expected payoff at every state (Econometrica, 1987).

- **[The Complexity of Computing a Nash Equilibrium](https://www.cs.ox.ac.uk/people/paul.goldberg/papers/SICOMP-dgp09.pdf)**: Daskalakis, Goldberg, and Papadimitriou establish PPAD-completeness for computing approximate Nash equilibria in three-player normal-form games with accuracy specified as part of the input. Their hardness reduction uses inverse-exponential additive accuracy and connects equilibrium computation with Brouwer fixed-point computation (SIAM Journal on Computing, 2009).

- **[Algorithmic Mechanism Design](https://www.cs.toronto.edu/~bor/304f16/nisan-ronen-AGT.pdf)**: Noam Nisan and Amir Ronen combine algorithms and payments for optimization with self-interested participants and develop truthful task-scheduling mechanisms. Their formal model uses dominant strategies and quasi-linear utilities (Games and Economic Behavior, 2001).

[Full game theory, mechanisms, and learning dynamics catalog](papers/foundations.md#game-theory-mechanisms-and-learning-dynamics).

### Multi-agent reinforcement learning

- **[Markov games as a framework for multi-agent reinforcement learning](https://aima.eecs.berkeley.edu/~russell/classes/cs294/f21/papers/Littman_ICML94_Markov_Games.pdf)**: Michael L. Littman formulates multi-agent reinforcement learning through Markov games and presents minimax-Q for two-player zero-sum settings (ICML, 1994).

- **[Multi-Agent Actor-Critic for Mixed Cooperative-Competitive Environments](https://arxiv.org/abs/1706.02275)**: Lowe et al. introduce MADDPG, an actor-critic approach to centralized training and decentralized execution in cooperative and competitive environments (NeurIPS, 2017).

- **[QMIX: Monotonic Value Function Factorisation for Deep Multi-Agent Reinforcement Learning](https://arxiv.org/abs/1803.11485)**: Rashid et al. train decentralized policies with a centralized value function (2018).

- **[The Surprising Effectiveness of PPO in Cooperative, Multi-Agent Games](https://arxiv.org/abs/2103.01955)**: Yu et al. evaluate PPO-based methods as baselines for cooperative multi-agent reinforcement learning (2021 preprint; NeurIPS, 2022).

- **[“Other-Play” for Zero-Shot Coordination](https://proceedings.mlr.press/v119/hu20a.html)**: Hu et al. introduce other-play to reduce dependence on arbitrary self-play conventions and evaluate coordination with unfamiliar agents and humans in Hanabi (ICML, 2020).

[Full multi-agent reinforcement learning catalog](papers/learning-and-communication.md#multi-agent-reinforcement-learning).

### Communication and emergent language

- **[Learning to Communicate with Deep Multi-Agent Reinforcement Learning](https://proceedings.neurips.cc/paper/2016/hash/c7635bfd99248a2cdef8249ef7bfbef4-Abstract.html)**: Foerster et al. introduce Reinforced Inter-Agent Learning (RIAL), which uses deep Q-learning, and Differentiable Inter-Agent Learning (DIAL), which propagates training gradients through noisy communication channels. Evaluation concerns shared-reward, partially observable tasks. DIAL uses centralized training and decentralized execution (NIPS, 2016).

- **[Learning Multiagent Communication with Backpropagation](https://papers.neurips.cc/paper/2016/hash/55b1927fdafef39c48e5b73b5d61ea60-Abstract.html)**: Sukhbaatar, Szlam, and Fergus introduce CommNet, which jointly learns continuous communication and agent policies for fully cooperative tasks (NeurIPS, 2016).

- **[A Social Semantics for Agent Communication Languages](https://www.csc2.ncsu.edu/faculty/mpsingh/papers/mas/ijcai-99-acl.pdf)**: Munindar P. Singh formalizes agent communication through public social commitments in temporal logic, with autonomous, heterogeneous agents as the intended setting (Issues in Agent Communication, 2000).

- **[Communicative Actions for Artificial Agents](https://cdn.aaai.org/ICMAS/1995/ICMAS95-009.pdf)**: Philip R. Cohen and Hector J. Levesque analyze semantic ambiguities in KQML and formalize requesting and informing through beliefs, goals, actions, and time. They illustrate compositional semantics by constructing a yes–no question from these speech acts (ICMAS, 1995).

- **[Natural Language Does Not Emerge ‘Naturally’ in Multi-Agent Dialog](https://aclanthology.org/D17-1321/)**: Kottur et al. show that high task success in a two-agent Task & Talk reference game can accompany uninterpretable, noncompositional protocols. They examine communication restrictions that encourage compositional structure within that game (EMNLP, 2017).

[Full communication and emergent language catalog](papers/learning-and-communication.md#communication-and-emergent-language).

### LLM team architectures and orchestration

- **[AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversations](https://openreview.net/forum?id=BAakY1hNKS)**: Wu et al. introduce customizable agents combining LLMs, human inputs, and tools. Conversation patterns are programmed in natural language and code (COLM, 2024).

- **[MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html)**: Hong et al. encode standardized operating procedures into prompt sequences and assign specialized roles in an assembly-line framework for software tasks (ICLR, 2024).

- **[CAMEL: Communicative Agents for "Mind" Exploration of Large Language Model Society](https://proceedings.neurips.cc/paper/2023/hash/a3621ee907def47c1b952ade25c67698-Abstract-Conference.html)**: Li et al. propose a role-playing framework using inception prompting to drive autonomous cooperation between two LLM agents (NeurIPS, 2023).

- **[Magentic-One: A Generalist Multi-Agent System for Solving Complex Tasks](https://arxiv.org/abs/2411.04468)**: Fourney et al. present a modular orchestrator-led multi-agent system for open-ended web and file-based tasks (2024).

- **[OpenHands: An Open Platform for AI Software Developers as Generalist Agents](https://proceedings.iclr.cc/paper_files/paper/2025/hash/a4b6ad6b48850c0c331d1259fc66a69c-Abstract-Conference.html)**: Wang et al. introduce an event-stream platform with sandboxed code execution, web browsing, and delegation to specialist agents. Evaluation covers software-engineering and browsing tasks (ICLR, 2025; [current project](https://github.com/OpenHands/OpenHands)).

[Full llm team architectures and orchestration catalog](papers/teams-and-applications.md#llm-team-architectures-and-orchestration).

### Debate, reasoning, and aggregation

- **[Improving Factuality and Reasoning in Language Models through Multiagent Debate](https://proceedings.mlr.press/v235/du24e.html)**: Du et al. evaluate multiple LLM instances debating over several rounds on factuality and reasoning tasks (ICML, 2024).

- **[Debate or Vote: Which Yields Better Decisions in Multi-Agent Large Language Models?](https://proceedings.neurips.cc/paper_files/paper/2025/hash/934252acd87f254d5d4672fbde283bd2-Abstract-Conference.html)**: Choi, Zhu, and Li separate voting from inter-agent discussion across seven NLP benchmarks and examine their respective contributions to debate performance (NeurIPS, 2025).

- **[Should we be going MAD? A Look at Multi-Agent Debate Strategies for LLMs](https://proceedings.mlr.press/v235/smit24a.html)**: Smit et al. compare debate and prompting strategies through accuracy, cost, and time. They examine sensitivity to protocol settings and agent agreement (ICML, 2024).

- **[Humans Correct Their Judgments Through Debate, but Weaker AI Models Do Not](https://arxiv.org/abs/2610.28539)**: Carro et al. compare debate, consultancy, voting, and deliberation with human and LLM judges across scientific and technological claims. They examine judgment revision under elicited or experimentally induced prior positions. Results concern author-written claims and specified judge configurations (2026 preprint).

- **[Self-Consistency Improves Chain of Thought Reasoning in Language Models](https://openreview.net/references/pdf?id=xIxIkdndPl)**: Wang et al. sample multiple reasoning paths from one language model and aggregate their final answers by majority vote. Evaluation covers arithmetic and commonsense reasoning. The method is a single-model sampling baseline for collaboration studies (ICLR, 2023).

[Full debate, reasoning, and aggregation catalog](papers/teams-and-applications.md#debate-reasoning-and-aggregation).

### Evaluation and failure analysis

- **[The StarCraft Multi-Agent Challenge](https://arxiv.org/abs/1902.04043)**: Samvelyan et al. introduce StarCraft II micromanagement tasks in which each allied unit acts from local observations. SMAC provides cooperative challenge maps, evaluation recommendations, and the PyMARL learning framework (AAMAS extended abstract, 2019; expanded preprint).

- **[Scalable Evaluation of Multi-Agent Reinforcement Learning with Melting Pot](https://proceedings.mlr.press/v139/leibo21a.html)**: Leibo et al. introduce a multi-agent reinforcement learning evaluation suite of test scenarios measuring generalization to novel social situations (ICML, 2021).

- **[The Hanabi Challenge: A New Frontier for AI Research](https://research.google/pubs/the-hanabi-challenge-a-new-frontier-for-ai-research/)**: Bard et al. establish Hanabi as an imperfect-information cooperation challenge, release its learning environment, and propose evaluation protocols for agent teams (Artificial Intelligence, 2020).

- **[PettingZoo: A Standard API for Multi-Agent Reinforcement Learning](https://proceedings.neurips.cc/paper_files/paper/2021/file/803f7c4c3ff61b71be53a0c803bfb57f-Paper.pdf)**: Terry et al. introduce the Agent Environment Cycle game model and a shared Python interface for multi-agent environments. They relate the model to partially observable stochastic games and examine implementation bugs caused by ambiguous environment-step semantics (NeurIPS, 2021; proceedings record titled *PettingZoo: Gym for Multi-Agent Reinforcement Learning*).

- **[Towards a Standardised Performance Evaluation Protocol for Cooperative MARL](https://proceedings.neurips.cc/paper_files/paper/2022/hash/249f73e01f0a2bb6c8d971b565f159a7-Abstract-Conference.html)**: Rihab Gorsane, Omayma Mahjoub, Ruan John de Kock, Roland Dubb, Siddarth Singh, and Arnu Pretorius analyze evaluation practices in 75 deep cooperative MARL papers from 2016–2022. They propose standards for baseline comparisons, uncertainty estimates, task aggregation, environment use, and reporting. The manually annotated sample is non-exhaustive, and the protocol concerns cooperative shared-reward settings (NeurIPS, 2022). Companion [MARL-eval](https://github.com/instadeepai/marl-eval) tools aggregate and plot experiment data.

[Full evaluation and failure analysis catalog](papers/teams-and-applications.md#evaluation-and-failure-analysis).

### Safety, security, and verification

- **[Adversarial Policies: Attacking Deep Reinforcement Learning](https://people.eecs.berkeley.edu/~russell/papers/iclr20-adversarial.pdf)**: Gleave et al. train adversarial opponent policies against fixed, black-box victims in zero-sum simulated robotics games. Opponent actions induce observations that disrupt the victims without directly modifying their inputs (ICLR, 2020).

- **[Alternating-Time Temporal Logic](https://www.cis.upenn.edu/~alur/Jacm02.pdf)**: Rajeev Alur, Thomas A. Henzinger, and Orna Kupferman introduce logics for specifying strategic abilities in open systems. Selective path quantifiers describe outcomes that coalitions can enforce within concurrent game structures (Journal of the ACM, 2002; expanded journal version of a 1997 conference paper).

- **[The Sybil Attack](https://www.microsoft.com/en-us/research/wp-content/uploads/2002/01/IPTPS2002.pdf)**: John R. Douceur analyzes how one faulty entity can present multiple identities and undermine distributed redundancy. His model establishes limits on validating distinct participants without a trusted identification authority, subject to explicit resource and coordination assumptions (IPTPS, 2002; adjacent distributed-trust foundation).

- **[MCMAS: A Model Checker for the Verification of Multi-Agent Systems](https://www.doc.ic.ac.uk/~alessio/papers/09/CAV-AL%2B.pdf)**: Alessio Lomuscio, Hongyang Qu, and Franco Raimondi present a symbolic model checker for temporal, epistemic, cooperation, and correctness properties. Verification operates on formal interpreted-system models of agents and their environment (CAV, 2009).

- **[Inter-Agent Influence: Evaluating Persuasion, Deception, and Coercion in Multi-Agent Systems](https://arxiv.org/abs/2611.04556)**: Smith et al. study prompted influence in five controlled pairwise settings: privacy review, code review, methodology review, scheduling, and automated research. The research setting tests persuasion only. Results depend on model pairings and interaction protocols; coercion uses supplied leverage. Oversight treatments permit further attempts after rejection, whereas baselines stop at the first decision (NeurIPS, 2026).

[Full safety, security, and verification catalog](papers/teams-and-applications.md#safety-security-and-verification).

### Social simulation and negotiation

- **[Generative Agents: Interactive Simulacra of Human Behavior](https://research.google/pubs/generative-agents-interactive-simulacra-of-human-behavior/)**: Park et al. populate a sandbox town with LLM agents that remember, reflect, and plan to produce believable individual and emergent social behavior (UIST, 2023; [preprint](https://arxiv.org/abs/2304.03442)).

- **[CICERO: Human-level play in the game of Diplomacy](https://www.science.org/doi/10.1126/science.ade9097)**: Meta's FAIR team report an agent combining a language model with planning and reasoning that reached human-level play in Diplomacy (Science, 2022).

- **[SOTOPIA: Interactive Evaluation for Social Intelligence in Language Agents](https://proceedings.iclr.cc/paper_files/paper/2024/hash/b3075b88e583a0e98d8b24338a613060-Abstract-Conference.html)**: Zhou et al. introduce an environment for evaluating social interactions among language agents (ICLR, 2024; [preprint](https://arxiv.org/abs/2310.11667)).

- **[Generative agent-based modeling with actions grounded in physical, social, or digital space using Concordia](https://arxiv.org/abs/2312.03664)**: Vezhnevets et al. release a library using a Game Master pattern to simulate generative agents grounded in physical, social, or digital space (2023).

- **[Deals Among Rational Agents](https://ijcai.org/proceedings/1985/17)**: Jeffrey S. Rosenschein and Michael R. Genesereth formalize communication, offers, and binding promises among agents with different goals. Their payoff-based model considers the current encounter and assumes that agreed joint actions are enforced (IJCAI, 1985).

[Full social simulation and negotiation catalog](papers/teams-and-applications.md#social-simulation-and-negotiation).

### Human teamwork and collective intelligence

- **[When combinations of humans and AI are useful: A systematic review and meta-analysis](https://www.nature.com/articles/s41562-024-02024-1)**: Michelle Vaccaro, Abdullah Almaatouq, and Thomas Malone synthesize 106 experiments comparing human–AI combinations with humans and AI alone. They distinguish improvement over humans alone from improvement over the stronger individual component (Nature Human Behaviour, 2024; [author manuscript](https://arxiv.org/html/2405.06087)).

- **[Ten Challenges for Making Automation a “Team Player” in Joint Human-Agent Activity](https://www.ihmc.us/wp-content/uploads/2021/04/17.-Team-Players.pdf)**: Gary Klein, David D. Woods, Jeffrey M. Bradshaw, Robert R. Hoffman, and Paul J. Feltovich propose requirements for human–agent teamwork. Their design agenda addresses common ground, mutual predictability, directability, visible status and intentions, attention management, and coordination costs (IEEE Intelligent Systems, 2004).

- **[Trust in Automation: Designing for Appropriate Reliance](https://journals.sagepub.com/doi/abs/10.1518/hfes.46.1.50_30392)**: John D. Lee and Katrina A. See review how context, automation characteristics, and cognitive processes relate to human trust and reliance. Their conceptual account addresses trust dynamics and display design as adjacent automation theory (Human Factors, 2004; publisher abstract).

- **[Pooling of Unshared Information in Group Decision Making: Biased Information Sampling During Discussion](https://www.uni-muenster.de/imperia/md/content/psyifp/aeechterhoff/vorlesungkommunikation/stasser_titus_unsharedinfogroupdisc_jpsp1985.pdf)**: Garold Stasser and William Titus study biased information sampling in human group discussions through a simulated political caucus. Shared information and existing preferences dominate discussion in the studied setting (Journal of Personality and Social Psychology, 1985).

- **[Transactive Memory: A Contemporary Analysis of the Group Mind](https://dtg.sites.fas.harvard.edu/DANWEGNER/pub/Wegner%20Transactive%20Memory.pdf)**: Daniel M. Wegner describes human-group memory as individual memory systems linked by communication, including knowledge of who stores particular information (1987).

[Full human teamwork and collective intelligence catalog](papers/teams-and-applications.md#human-teamwork-and-collective-intelligence).

### Robotics, swarms, and collective control

- **[A Formal Analysis and Taxonomy of Task Allocation in Multi-Robot Systems](https://ai.stanford.edu/~gerkey/research/final_papers/mrta-taxonomy.pdf)**: Gerkey and Matarić classify multi-robot task-allocation problems and relate them to optimization methods. The analysis assumes independently assignable tasks (2004).

- **[Swarm robotics: a review from the swarm engineering perspective](https://link.springer.com/article/10.1007/s11721-012-0075-2)**: Brambilla et al. review swarm robotics through taxonomies of design and analysis methods and collective behaviors. They examine systematic modeling, verification, validation, and deployment of robot swarms coordinated through local interactions (Swarm Intelligence, 2013; review).

- **[Consensus and Cooperation in Networked Multi-Agent Systems](https://murray.cds.caltech.edu/index.php/Consensus_and_Cooperation_in_Networked_Multi-Agent_Systems)**: Reza Olfati-Saber, J. Alex Fax, and Richard M. Murray organize consensus analysis around graph structure, directed information flow, changing topology, communication delays, and convergence speed. Guarantees depend on the graph and timing conditions of each model (Proceedings of the IEEE, 2007).

- **[Programmable self-assembly in a thousand-robot swarm](https://ssr.princeton.edu/sites/g/files/toruqf2946/files/documents/science2014-rubenstein.pdf)**: Michael Rubenstein, Alejandro Cornejo, and Radhika Nagpal demonstrate two-dimensional shape formation with 1,024 Kilobots using local communication and distance sensing. Robots receive the target shape in advance, and four manually placed seed robots establish its position and orientation (Science, 2014).

- **[The Best-of-n Problem in Robot Swarms: Formalization, State of the Art, and Novel Perspectives](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2017.00009/full)**: Gabriele Valentini, Eliseo Ferrante, and Marco Dorigo formalize discrete collective-choice problems in robot swarms. They classify problems by option quality and the time needed to sample it. A second taxonomy organizes decision strategies by bottom-up and top-down design approaches (Frontiers in Robotics and AI, 2017; survey).

[Full robotics, swarms, and collective control catalog](papers/teams-and-applications.md#robotics-swarms-and-collective-control).

## Researchers & labs

### Social simulation researchers

- **[Joel Z. Leibo](https://www.jzleibo.com/)**: Google DeepMind; co-creator of Melting Pot and Concordia, with research on multi-agent cooperation and cultural evolution.
- **[Alexander Vezhnevets](https://www.vezhnick.com/)**: Google DeepMind; first author of Concordia’s introductory paper, with research on generative agent-based modeling.
- **[Allan Dafoe](https://www.allandafoe.com/)**: Google DeepMind; founder of the Centre for the Governance of AI and the Cooperative AI Foundation.
- **[Edgar A. Duéñez-Guzmán](https://duenez.evolicious.org/)**: Game theory and multi-agent reinforcement learning; contributor to Melting Pot and Concordia.
- **[Edward Hughes](https://edwardhughes.io/)**: Co-founder and chief scientist at Inherent; research on cooperative AI, cultural evolution of cooperation among LLM agents, and ad hoc human–AI collaboration.

- **[Robert Axelrod](https://fordschool.umich.edu/faculty/robert-axelrod)**: University of Michigan, emeritus; research on cooperation, complex adaptive systems, and agent-based models of social behavior.
- **[Ostrom Workshop](https://ostromworkshop.indiana.edu/about/index.html)**: Indiana University; research on commons governance, cybersecurity and Internet governance, data and information governance, and political economy. Elinor and Vincent Ostrom founded the workshop in 1973.
- **[Joshua M. Epstein and the Agent-Based Modeling Laboratory](https://publichealth.nyu.edu/faculty/joshua-epstein)**: New York University; research on complex social dynamics through agent-based modeling, with applications to infectious disease, norms, economic dynamics, and social classes. Epstein is the lab’s founding director.
- **[Robert L. Axtell](https://science.gmu.edu/directory/robert-axtell)**: George Mason University; research combining large-scale agent-based models with empirical microdata, including firm dynamics, markets, inequality, and policy. Co-author of Growing Artificial Societies.
- **[Kathleen M. Carley and CASOS](https://www.cmu.edu/casos-center/index.html)**: Carnegie Mellon University; research on social and organizational systems through dynamic network analysis and agent-based modeling. Carley directs the Center for Computational Analysis of Social and Organizational Systems.
- **[Nigel Gilbert and CRESS](https://www.surrey.ac.uk/people/nigel-gilbert)**: University of Surrey; research on computational sociology, agent-based modeling methodology, and public-policy evaluation. Gilbert directs the Centre for Research in Social Simulation.

- **[Michael S. Bernstein](https://hci.stanford.edu/msb/)**: Research on social computing, human collaboration, and generative agent simulations.
- **[Joon Sung Park](https://www.joonsungpark.com/)**: Research on generative agents with memory, reflection, and planning, including simulations grounded in human self-reports.

### Cooperative AI and game theory researchers

- **[Vincent Conitzer](https://www.cs.cmu.edu/~conitzer/)**: Carnegie Mellon University; directs FOCAL, on game-theoretic foundations of cooperative AI.
- **[Surbhi Goel](https://www.surbhigoel.com/)**: University of Pennsylvania; research on learning theory, model agreement, collaborative prediction, and interaction protocols for human–AI collaboration.
- **[Jason Hartline](https://www.mccormick.northwestern.edu/research-faculty/directory/profiles/hartline-jason.html)**: Northwestern University; research on algorithmic mechanism design, auction theory, approximation, and decision-theoretic evaluation of human–AI decisions.
- **[Aaron Roth](https://www.cis.upenn.edu/~aaroth/)**: University of Pennsylvania; research on game theory, mechanism design, learning theory, calibrated forecasting, and collaborative information aggregation.
- **[Craig Boutilier](https://research.google/people/craigboutilier/)**: Google; principal scientist researching decision-making under uncertainty, multiagent decision processes, mechanism design, preference elicitation, and social choice.
- **[Moshe Tennenholtz](https://dds.technion.ac.il/people/academic-staff/moshe-tennenholtz/)**: Technion; research on artificial social systems, learning in strategic environments, program equilibrium, mediated equilibrium, and reputation systems.
- **[Drew Fudenberg](https://economics.mit.edu/people/faculty/drew-fudenberg)**: MIT; research on learning and equilibrium in games, repeated games, and reputation effects.
- **[David K. Levine](https://pure.royalholloway.ac.uk/en/persons/david-levine/)**: Royal Holloway, University of London; research on learning in games and dynamic games.
- **[Sergiu Hart](https://math.huji.ac.il/~hart/)**: Hebrew University of Jerusalem; emeritus professor researching learning and adaptation in games, equilibrium dynamics, and mechanism design.
- **[H. Peyton Young](https://www.nuffield.ox.ac.uk/people/profiles/peyton-young/)**: Nuffield College, University of Oxford; research on the evolution of social norms and institutions and learning in strategic environments.
- **[Brian Skyrms](https://philosophy.stanford.edu/people/brian-skyrms)**: UC Irvine and Stanford University, where he is an emeritus professor; research on evolution and learning in games, signaling, information transfer, and social contracts.
- **[William H. Sandholm](https://users.ssc.wisc.edu/~whs/)**: University of Wisconsin–Madison researcher, deceased in 2020; work on population games and dynamic models of evolution and learning in games.

- **[René Carmona](https://carmona.princeton.edu/)**: Princeton University, professor emeritus; research on stochastic control, stochastic games, mean-field games, and reinforcement learning.

- **[François Delarue](https://math.univ-cotedazur.fr/u/delarue/)**: Université Côte d’Azur, Laboratoire J. A. Dieudonné; research on stochastic analysis, probability, partial differential equations, and mean-field models and games.

- **[Minyi Huang](https://carleton.ca/math/people/minyi-huang/)**: Carleton University; research on mean-field games and control, games over large networks, and stochastic algorithms in distributed multiagent systems.

- **[Peter E. Caines](https://www.mcgill.ca/cim/caines)**: McGill University; research on stochastic systems, mean-field control and games, graphon models, and systems on complex networks.

- **[Roland P. Malhamé](https://www.polymtl.ca/expertises/en/malhame-roland-p)**: Polytechnique Montréal, adjunct professor; research on stochastic systems and control, mean-field games, and decentralized coordination of energy systems.
- **[Michael P. Wellman](https://strategicreasoning.org/michael-p-wellman/)**: University of Michigan; empirical game-theoretic analysis and market games.
- **[David C. Parkes](https://parkes.seas.harvard.edu/)**: Harvard University; mechanism design and economics-and-computation.
- **[Tim Roughgarden](https://www.ias.edu/scholars/tim-roughgarden)**: Institute for Advanced Study; research on algorithmic game theory, auctions, markets, and network games.
- **[Éva Tardos](https://www.cs.cornell.edu/people/tardos)**: Cornell University; research on algorithmic game theory, network games, auctions, and equilibrium efficiency.
- **[Noam Nisan](https://iias.huji.ac.il/people/noam-nisan-0)**: Hebrew University of Jerusalem; research on algorithmic game theory, electronic markets, and auctions.
- **[Christos Papadimitriou](https://www.engineering.columbia.edu/faculty-staff/directory/christos-papadimitriou)**: Columbia University; research on algorithms, computational complexity, and algorithmic game theory.
- **[Constantinos Daskalakis](https://people.csail.mit.edu/costis/)**: MIT; research on computation theory, game theory, multi-agent learning, economics, and statistics.
- **[Michal Feldman](https://www.mfeldman.sites.tau.ac.il/)**: Tel Aviv University; research on algorithmic game theory, auctions, markets, contracts, and networks under uncertainty.
- **[Michael Kearns](https://www.cis.upenn.edu/~mkearns/)**: University of Pennsylvania; research on machine learning, algorithmic game theory, microeconomics, and strategic interaction in social networks.
- **[Ariel Procaccia](https://seas.harvard.edu/person/ariel-procaccia)**: Harvard University; research on computational social choice, algorithmic fairness, resource allocation, and collective decision-making.
- **[Haris Aziz](https://www.unsw.edu.au/staff/haris-aziz)**: UNSW Sydney; research on multi-agent systems, computational social choice, fair division, market design, and algorithmic game theory.
- **[Nisarg Shah](https://www.cs.toronto.edu/~nisarg/)**: University of Toronto; research on computational social choice, fair allocation, mechanism design, and algorithmic fairness.
- **[Martin Lackner](https://martin.lackner.xyz/)**: University of Applied Sciences St. Pölten; research on computational social choice, multiwinner elections, participatory budgeting, and temporal fairness.
- **[Piotr Skowron](https://promotorzy.szkolydoktorskie.uw.edu.pl/en/promotor/2233)**: University of Warsaw; research on fair representation, committee elections, participatory budgeting, resource allocation, and matching.
- **[Dominik Peters](https://www.dominik-peters.de/)**: CNRS at LAMSADE, Université Paris Dauphine–PSL; research on voting, preference aggregation, proportional representation, and fair allocation.
- **[Edith Elkind](https://www.mccormick.northwestern.edu/research-faculty/directory/profiles/elkind-edith.html)**: Northwestern University; research on algorithmic collective decision-making, voting, participatory budgeting, and coalition formation.
- **[Ulle Endriss](https://staff.fnwi.uva.nl/u.endriss/)**: University of Amsterdam; leads the COMSOC Group, with research on computational social choice, formal methods for multi-agent systems, and knowledge representation.
- **[Felix Brandt](https://www.professoren.tum.de/en/brandt-felix)**: Technical University of Munich; research on mathematical and computational foundations of autonomous-agent interaction, algorithmic game theory, and computational social choice.
- **[Reshef Meir](https://reshef.net.technion.ac.il/)**: Technion; research on computational game theory, strategic behavior, and mechanism design for rational and bounded-rational agents.
- **[Inbal Talgam-Cohen](https://www.inbaltalgam.com/)**: Tel Aviv University; research on algorithmic game theory, contract design, and incentives in learning and AI systems.
- **[Nicole Immorlica](https://www.microsoft.com/en-us/research/people/nicimm/)**: Yale University and Microsoft Research; research on economics and computation, auction and market design, and social networks.
- **[Brendan Lucier](https://www.microsoft.com/en-us/research/people/brlucier/)**: Microsoft Research; research on game theory, algorithms, market design, and strategic behavior in online platforms.
- **[Yang Cai](https://cadmy.yale.edu/yang-cai-research-focus)**: Yale University; research on multi-agent learning, algorithmic mechanism design, and information design.
- **[Nika Haghtalab](https://people.eecs.berkeley.edu/~nika/)**: UC Berkeley; research on collaborative learning, learning in markets, incentive-aware learning, and robust machine learning.
- **[Eric Mazumdar](https://www.ericmazumdar.com/)**: Caltech; research on learning in games, multi-agent reinforcement learning, and strategic decision-making.
- **[Lewis Hammond](https://lewishammond.com/)**: Cooperative AI Foundation; multi-agent risk and safety.
- **[Jesse Clifton](https://longtermrisk.org/author/jesse-clifton/)**: Research on bargaining and AI conflict; trustee of the Cooperative AI Foundation and Center on Long-Term Risk.

- **[Kevin Leyton-Brown and UBC’s Game Theory & Decision Theory group](https://www.cs.ubc.ca/cs-research/lci/research-groups/game-theory-decision-theory)**: Research on algorithmic game theory, multiagent systems, mechanism design, auctions, and decision processes.

- **[Bo An and the Agent Mediated Intelligence Research Group](https://personal.ntu.edu.sg/boan/index.html)**: Research on multi-agent systems, computational game theory, reinforcement learning, automated negotiation, and resource allocation.

- **[Lones Smith](https://lonessmith.com/research/)**: University of Wisconsin–Madison; research on Bayesian learning, informational herding, game theory, and information economics.
- **[Peter Norman Sørensen](https://researchprofiles.ku.dk/en/persons/peter-norman-s%C3%B8rensen/)**: University of Copenhagen; research on asymmetric information, herding behavior, and prediction markets.
- **[John N. Tsitsiklis](https://www.mit.edu/~jnt/home.html)**: MIT, post-tenure; research on distributed computation, decentralized decision-making, optimization, and control. Co-author of Parallel and Distributed Computation: Numerical Methods.
- **[Dimitri P. Bertsekas](https://news.mit.edu/2026/dimitri-bertsekas-influential-computer-scientist-prolific-author-dies-0722)**: Historical profile of the MIT and Arizona State University researcher whose work included distributed computation, optimization, dynamic programming, and reinforcement learning. He died in 2026.
- **[Asuman Ozdaglar](https://mitibm.mit.edu/people/asu-ozdaglar/)**: MIT; research on optimization, game theory, and the analysis of technological, social, and economic multi-agent networks.

- **[Christian Hilbe](https://it-u.at/en/research/professors/christian-hilbe/)**: IT:U; research on evolutionary game theory, repeated games, cooperation, and social behavior through mathematical models, simulations, and behavioral experiments.

### Behavioral game theory and experimental economics researchers

- **[Alvin E. Roth](https://profiles.stanford.edu/alvin-roth)**: Stanford University; research on matching, market design, game theory, and experimental economics.

- **[Ido Erev](https://dds.technion.ac.il/people/academic-staff/ido-erev/)**: Technion; research on decisions from experience, behavioral learning, choice prediction, and the interaction between incentives and choice environments.

- **[Colin F. Camerer](https://www.hss.caltech.edu/people/colin-f-camerer)**: Caltech; research on behavioral game theory, experimental economics, and limited strategic thinking. His work studies human decisions, games, and markets using psychology and neuroscience.

- **[Thomas R. Palfrey](https://www.hss.caltech.edu/people/thomas-r-palfrey)**: Caltech, professor emeritus; research on game theory, experimental economics, and strategic behavior under incomplete information, including auctions, bargaining, committee decisions, and mechanism design.

- **[Charles R. Plott](https://www.hss.caltech.edu/people/charles-r-plott)**: Caltech, professor emeritus; research on experimental economics, mechanism and institutional design, information aggregation, voting, and market coordination.

- **[Ernst Fehr](https://www.econ.uzh.ch/en/people/faculty/fehr.html)**: University of Zurich; research on human cooperation, social preferences, norms, incentives, and institutions.

- **[Simon Gächter](https://www.nottingham.ac.uk/economics/people/simon.gaechter)**: University of Nottingham; behavioral experiments on voluntary cooperation, free riding, punishment, and material and psychological incentives.

### Classical multi-agent systems researchers

- **[Michael Wooldridge](https://www.cs.ox.ac.uk/people/michael.wooldridge/)**: Research on the foundations of autonomous agents and multi-agent systems.
- **[Leila Amgoud](https://www.irit.fr/~Leila.Amgoud/)**: CNRS at IRIT; research on argumentation, nonmonotonic reasoning, negotiation, decision-making, trust modeling, and explainability.
- **[Matthias Thimm](https://www.mthimm.de/index.html)**: FernUniversität in Hagen; research on formal argumentation, argumentation algorithms and solvers, inconsistency measurement, and belief merging and revision.
- **[Henry Prakken](https://www.uu.nl/staff/HPrakken)**: Utrecht University; research on computational models of argumentation and artificial intelligence and law.
- **[Francesca Toni](https://www.doc.ic.ac.uk/~ft/research.html)**: Imperial College London; research on computational argumentation, explainable AI, argument mining, knowledge representation, and multi-agent systems.
- **[Sonja Smets](https://www.uva.nl/en/profile/s.j.l.smets)**: University of Amsterdam, ILLC; research on dynamic epistemic logic, knowledge and belief change, communication, and social epistemology.
- **[Alexandru Baltag](https://sites.google.com/site/thealexandrubaltagsite/welcome)**: University of Amsterdam, ILLC; research on dynamic epistemic logic, multi-agent information flow, belief revision, group knowledge, and belief aggregation.
- **[Thomas Bolander](https://people.compute.dtu.dk/tobo/)**: DTU Compute, Technical University of Denmark; research on epistemic logic, social intelligence, multi-agent systems, and automated planning.
- **[Hector Geffner](https://www-i6.informatik.rwth-aachen.de/~hector.geffner/)**: RWTH Aachen University; research on reasoning, action, learning, planning, and representations for general planning policies.
- **[Christian Muise](https://www.cs.queensu.ca/people/Christian/Muise)**: Queen’s University; research on automated planning, planning under uncertainty, action-model acquisition, and goal-oriented dialogue.
- **[Vaishak Belle](https://www.vaishakbelle.org/about/)**: University of Edinburgh; research on logic and learning, automated planning, and reasoning about knowledge and belief.
- **[Yoav Shoham](https://profiles.stanford.edu/yoav-shoham)**: Stanford University, professor emeritus; research on multi-agent learning, game theory, agent-oriented programming, and logical foundations of multi-agent systems.
- **[Nancy Lynch and the Theory of Distributed Systems Group](https://www.csail.mit.edu/research/theory-distributed-systems-group)**: MIT CSAIL; research on distributed algorithms, impossibility results, and formal system models. Topics include resource allocation, reliable communication, wireless coordination, and biological distributed algorithms.
- **[Hagit Attiya](https://hagit.net.technion.ac.il/)**: Technion; research on distributed and concurrent computing, including shared-memory algorithms, synchronization, fault tolerance, and impossibility results.
- **[Shlomi Dolev](https://www.cs.bgu.ac.il/~dolev/)**: Ben-Gurion University of the Negev; research on distributed computing, self-stabilization, fault tolerance, communication networks, and swarms.
- **[Joseph Y. Halpern](https://www.cs.cornell.edu/home/halpern/)**: Cornell University researcher, deceased in 2026; work on reasoning about knowledge and uncertainty, game and decision theory, causality, and fault-tolerant distributed computing.
- **[Ronald Fagin](https://ronfagin.com/papers/500-resume.pdf)**: Retired IBM Fellow; work on reasoning about knowledge, applications of logic, and rank and score aggregation. Co-authored Reasoning about Knowledge. The link is his author CV.
- **[Yoram Moses](https://cris.technion.ac.il/en/persons/yoram-moses/)**: Professor emeritus at Technion; research on knowledge, coordination, distributed systems, and multi-agent systems.
- **[Moshe Y. Vardi](https://profiles.rice.edu/faculty/moshe-y-vardi)**: Rice University; research on logic, automated reasoning, knowledge in multi-agent systems, and formal verification.
- **[Alessio Lomuscio](https://www.doc.ic.ac.uk/~alessio/about.html)**: Imperial College London; research on formal verification of autonomous and multi-agent systems, including swarms and learning-enabled agents. His work addresses temporal, epistemic, and strategic properties.
- **[Rineke Verbrugge](https://www.rug.nl/staff/l.c.verbrugge/?lang=en)**: University of Groningen; research on logic for multi-agent systems, higher-order social cognition, and formal approaches to teamwork.
- **[Wiebe van der Hoek](https://www.liverpool.ac.uk/people/wiebe-van-der-hoek/research)**: Research on epistemic and dynamic epistemic logic, belief revision, logical foundations of agent programming, cooperation, and game theory.
- **[Wojciech Jamroga](https://home.ipipan.waw.pl/w.jamroga/)**: Polish Academy of Sciences and Nicolaus Copernicus University; research on modal logics for multi-agent systems, strategic reasoning under imperfect information, and formal verification.
- **[Jeffrey S. Rosenschein](https://www.cs.huji.ac.il/~jeff/)**: Hebrew University of Jerusalem; research on game-theoretic foundations of multi-agent systems, negotiation, planning, computational social choice, and preference aggregation.
- **[Piotr Gmytrasiewicz](https://cs.uic.edu/profiles/piotr-gmytrasiewicz/)**: University of Illinois Chicago; research on rational multi-agent planning, recursive models of other agents, and communication, including interactive POMDPs.
- **[Prashant Doshi](https://www.ai.uga.edu/directory/people/prashant-doshi)**: University of Georgia; research on decision-making under uncertainty in multi-agent systems, interactive POMDPs, and inverse reinforcement learning.
- **[Gerhard Weiss](https://www.maastrichtuniversity.nl/gb-weiss)**: Maastricht University; research on multi-agent systems, multi-agent and distributed learning, automated negotiation, scheduling, and cognitive robotics.
- **[Nick Jennings](https://www.lboro.ac.uk/services/vco/smt/vc-prof-jennings/)**: Research on agent-based computing and engineering systems containing humans and software agents in open, dynamic environments.
- **[Milind Tambe and Teamcore](https://seas.harvard.edu/person/milind-tambe)**: Research on multiagent reasoning, game theory, reinforcement learning, and resource allocation for public health, conservation, and security.
- **[Katia Sycara](https://www.ri.cmu.edu/ri-faculty/katia-sycara/)**: Research on multi-agent systems, human–robot interaction, adversarial reasoning, and negotiation.
- **[Liz Sonenberg](https://acems.org.au/our-people/liz-sonenberg)**: University of Melbourne; work on foundations of agent-based teamwork, socially oriented software agents, and computational models of human decision-making.
- **[Barbara J. Grosz](https://grosz.seas.harvard.edu/)**: Harvard University; research on collaborative planning, multi-agent teamwork, natural-language dialogue, and human–computer interaction.
- **[Victor Lesser](https://www.cics.umass.edu/about/directory/victor-lesser)**: University of Massachusetts Amherst, Distinguished Professor Emeritus; research on multi-agent systems, distributed AI, and the control and organization of complex AI systems.
- **[Jiming Liu](https://www.hkbu.edu.hk/en/about/university-officers/professor-liu-jiming.html)**: Hong Kong Baptist University; research on autonomous agents, multi-agent autonomy-oriented computing, Web intelligence, and modeling complex systems.
- **[Munindar P. Singh](https://www.csc2.ncsu.edu/faculty/mpsingh/mps/)**: North Carolina State University; research on multiagent communication protocols, social commitments, and sociotechnical systems.
- **[Tim Finin](https://userpages.cs.umbc.edu/finin/)**: University of Maryland, Baltimore County; work on agent communication languages, KQML, knowledge sharing, and semantic policies for distributed agents and services.
- **[Lalana Kagal](https://people.csail.mit.edu/lkagal/)**: MIT CSAIL; research on semantic policies, decentralized information systems, and automated compliance with social norms and legal rules.
- **[Alessandro Ricci](https://www.unibo.it/sitoweb/a.ricci/research)**: University of Bologna; research on agent-oriented programming, coordination models and infrastructure, environments for BDI agents, and agent-based simulation.
- **[Mehdi Dastani](https://research-portal.uu.nl/en/persons/mehdi-dastani/)**: Utrecht University; research on multi-agent programming languages, formal reasoning about agents, agent-based social simulation, and norm enforcement.
- **[Louise Dennis and Autonomy and Verification](https://www.cs.manchester.ac.uk/research/expertise/autonomy-and-verification/)**: University of Manchester; research on agent programming, formal verification, and the analysis of autonomous software, robots, and swarms. Dennis leads the research area.
- **[Leon van der Torre and ICR](https://icr.uni.lu/)**: University of Luxembourg; research on normative multi-agent systems, autonomous cognitive agents, computational social choice, and logic-based knowledge representation and reasoning. Van der Torre leads the Individual and Collective Reasoning group.
- **[Guido Governatori](https://staff-profiles.cqu.edu.au/home/view/29192)**: CQUniversity; research on non-classical logics and automated reasoning, with applications to normative reasoning, multi-agent systems, and business processes.
- **[Guido Boella](https://unifind.unito.it/resource/person/2419?language=en-US)**: University of Turin, Department of Computer Science; work on normative multi-agent systems, including constitutive, substantive, and procedural norms.
- **[Jaime Simão Sichman](https://www2.pcs.usp.br/~jaime/index_engl.html)**: University of São Paulo; research on social and organizational reasoning in multi-agent systems, agent-based social simulation, and cognitive agent models.
- **[Olivier Boissier](https://www.emse.fr/~boissier/)**: Mines Saint-Étienne and LIMOS; research on multi-agent coordination and control, organization-oriented programming, and multi-agent programming models and tools, including MOISE and JaCaMo.
- **[Jomi F. Hübner](https://jomifred.github.io/)**: Federal University of Santa Catarina; research on agent programming languages, organizational and normative models, and multi-agent programming frameworks, including Jason and JaCaMo.
- **[Rafael H. Bordini](https://jason-lang.github.io/)**: Research on BDI agent programming and multi-agent systems. Co-develops Jason, an interpreter for an extended AgentSpeak language with speech-act-based inter-agent communication.
- **[Koen Hindriks](https://vu.nl/nl/onderzoek/wetenschappers/koen-hindriks)**: Vrije Universiteit Amsterdam; research on cognitive agent programming, conversational agents, social robotics, and human–AI interaction.
- **[Michael Winikoff](https://people.wgtn.ac.nz/michael.winikoff/about)**: Victoria University of Wellington; research on agent-oriented software engineering, programming languages, logic, and formal methods, including the Prometheus methodology.
- **[Lin Padgham](https://www.ifaamas.org/memoriam.html)**: RMIT University researcher, deceased in 2026; work on agent-oriented software engineering, the Prometheus methodology, BDI agents, and agent-based evacuation simulation.
- **[Luc Steels](https://www.upf.edu/web/icrea-luc-steels)**: Research on theoretical models of language evolution and communication experiments with populations of virtual agents and robots.
- **[Carles Sierra](https://www.iiia.csic.es/~sierra/)**: IIIA-CSIC; research on automated negotiation, auctions, electronic institutions, and agreement technologies for multi-agent systems.
- **[Cristiano Castelfranchi](https://www.istc.cnr.it/it/people/cristiano-castelfranchi)**: Associate researcher at ISTC-CNR; research on autonomous agency, social norms, trust, delegation, and collective action.
- **[Rino Falcone and the Trust Theory and Technology Group](https://www.istc.cnr.it/en/people/rino-falcone)**: ISTC-CNR; research on computational models of trust, delegation, and social cooperation in multi-agent systems. Falcone coordinates the group.
- **[Pinar Yolum Birbil](https://www.uu.nl/staff/PYolumBirbil)**: Utrecht University; research on multi-agent systems, trust, privacy, and human–AI collaboration.
- **[Katsumi Inoue](https://research.nii.ac.jp/ig/)**: National Institute of Informatics; research on knowledge representation, reasoning, and machine learning, including logic-based belief diffusion in multi-agent networks. The Inoue Group is part of NII’s Sugiyama Laboratory.
- **[Makoto Yokoo and the Multi-Agent Laboratory](https://agent.inf.kyushu-u.ac.jp/yokoo-lab/?lang=en&page_id=38)**: Research on distributed constraint reasoning, auctions, matching, and mechanism design for coordinating humans and software agents.
- **[William Yeoh](https://engineering.washu.edu/faculty/William-Yeoh.html)**: Research on distributed constraint optimization, planning, and scheduling for human-aware agent systems.
- **[Boi Faltings](https://people.epfl.ch/boi.faltings?lang=en)**: EPFL professor emeritus; research on distributed constraint optimization, multi-agent coordination, computational game theory, and truthful information elicitation.
- **[Sven Koenig](https://ics.uci.edu/?people=sven-koenig)**: University of California, Irvine; research on heuristic search, planning, multi-agent coordination, and multi-agent pathfinding.
- **[Ariel Felner](https://felner.wixsite.com/home)**: Ben-Gurion University of the Negev; research on heuristic search, multi-agent pathfinding, bidirectional search, and multi-objective search.
- **[Rina Dechter](https://ics.uci.edu/?people=rina-dechter)**: University of California, Irvine; research on automated reasoning, search, constraint processing, and probabilistic reasoning. These are adjacent reasoning foundations for the listed constraint and temporal-planning work.
- **[Michael N. Huhns](https://www.cse.sc.edu/~huhns/)**: University of South Carolina, professor emeritus; research on distributed AI, multi-agent systems, service-oriented computing, and computational sociotechnical systems.
- **[Les Gasser](https://ischool.illinois.edu/news-events/news/2018/10/professor-les-gasser-passes-away)**: Historical profile of the University of Illinois researcher and co-editor of foundational distributed-AI collections. His work included social informatics, information systems, and large-scale distributed simulation; he died in 2018.
- **[Keith Decker](https://www.cis.udel.edu/people/faculty/keith-decker/)**: University of Delaware; research on multi-agent systems, computational organization design, distributed planning and scheduling, and multi-agent learning.
- **[Maria Gini](https://cse.umn.edu/cs/maria-gini)**: University of Minnesota; research on autonomous-agent decision-making, distributed task allocation, swarm robotics, and exploration of unknown environments.
- **[Edmund Durfee](https://arc.engin.umich.edu/faculty/ed-durfee/)**: Research on multiagent planning and coordination, human–agent teaming, and automated decision-making.
- **[Kate Larson](https://cs.uwaterloo.ca/~klarson/)**: University of Waterloo; research on multiagent systems, strategic reasoning under computational limits, mechanism design, negotiation, and cooperation.
- **[Shlomo Zilberstein](https://www.cics.umass.edu/about/directory/shlomo-zilberstein)**: University of Massachusetts Amherst; research on planning and decision-making under uncertainty and computational limits, including collaborative and adversarial multi-agent settings. Directs the Resource-Bounded Reasoning Lab.
- **[Sarit Kraus](https://cs.biu.ac.il/node/81)**: Bar-Ilan University; research on multi-agent systems, automated negotiation, human–agent interaction, AI security, and language models.

### Multi-agent learning researchers

- **[Michael L. Littman](https://vivo.brown.edu/display/mlittman)**: Brown University; research on reinforcement learning, multi-agent learning, and decision-making under uncertainty.
- **[Amy Greenwald](https://cs.brown.edu/people/faculty/amy/)**: Brown University; research on multi-agent systems, reinforcement learning, algorithmic game theory, and the dynamics of agent interactions.
- **[Marc Lanctot](https://mlanctot.info/)**: Research on game-theoretic multi-agent reinforcement learning, equilibrium computation, and search. His work includes OpenSpiel, policy-space response oracles, and Monte Carlo counterfactual regret minimization.
- **[Rahul Savani](https://www.csc.liv.ac.uk/~rahul/)**: University of Liverpool; research on computational game theory, equilibrium computation, and multi-agent reinforcement learning. Co-leads development of Gambit for computation in finite games.
- **[Kagan Tumer](https://engineering.oregonstate.edu/about/directory/kagan-tumer)**: Oregon State University; research on multi-agent learning and coordination, distributed reinforcement learning, and multi-objective learning, with applications to robot teams and distributed sensors.
- **[David Wolpert](https://www.santafe.edu/people/profile/david-wolpert)**: Santa Fe Institute; research on collective intelligence, distributed control, optimization, and foundations of machine learning.
- **[Sean Luke](https://cina.gmu.edu/people/sean-luke/)**: George Mason University; research on multi-agent learning, evolutionary computation, robot swarms, and simulation development. His software contributions include MASON and ECJ.
- **[Liviu Panait](https://research.google/people/author35544/)**: Research on machine learning, multi-agent systems, computer games, and artificial life. Co-author of the MASON simulation toolkit and ECJ evolutionary computation library.
- **[Matthew E. Taylor and the Intelligent Robot Learning Lab](https://apps.ualberta.ca/directory/person/mtaylor3)**: University of Alberta; research on reinforcement learning, multi-agent systems, human-in-the-loop AI, and robotics. Taylor directs the lab, which studies fundamental learning methods and applications in simulated and physical environments.
- **[Sandip Sen](https://sandip.ens.utulsa.edu/)**: University of Tulsa; research on multi-agent learning, cooperation, trust, and coordination.
- **[Ana Bazzan](https://anabazzan.github.io/)**: Visiting researcher at the University of São Paulo; research on multi-agent reinforcement learning, game-theoretic coordination, agent-based simulation, and urban mobility.
- **[Ann Nowé](https://ai.vub.ac.be/team/ann-nowe/)**: Vrije Universiteit Brussel; research on multi-agent and multi-criteria reinforcement learning, including transparency and formal verification of RL policies.
- **[Shie Mannor](https://rlrl.net.technion.ac.il/shie-mannor/)**: Technion; research on reinforcement learning, learning in multi-agent systems, stochastic and dynamic games, and decision-making under uncertainty.
- **[Tatjana Chavdarova](https://chavdarova.github.io/)**: TU Wien; leads the Game-Theoretic Machine Learning group, with research on learning in games, multi-agent reinforcement learning, and mechanism design.
- **[Tamer Başar](https://tamerbasar.csl.illinois.edu/)**: Emeritus and research professor at the University of Illinois Urbana-Champaign; research on multi-agent reinforcement learning, dynamic games, stochastic teams, and distributed control.

- **[Nicolò Cesa-Bianchi](https://cesa-bianchi.di.unimi.it/index.html)**: University of Milan; research on online learning, sequential decision-making, digital markets, and multi-agent learning.
- **[Gábor Lugosi](https://bse.eu/people/lugosi-gabor)**: ICREA, Universitat Pompeu Fabra, and Barcelona School of Economics; research on learning theory, online learning, sequential optimization, and game-theoretic learning.
- **[Sham Kakade](https://shamulent.github.io/)**: Harvard University; research on reinforcement learning, sequential decision-making, and multi-agent learning, including sample complexity and limits of independent learning in Markov games.
- **[Kaiqing Zhang](https://kzhang66.github.io/index.html)**: University of Maryland, College Park; research on multi-agent reinforcement learning, game theory, and control.
- **[Chi Jin](https://sites.google.com/view/cjin/home)**: Princeton University, currently on sabbatical at OpenAI; research on reinforcement learning, multi-agent learning, game theory, and LLM reasoning.
- **[Jakob Foerster](https://www.jakobfoerster.com/)**: University of Oxford (BOLD) and Meta FAIR; deep multi-agent reinforcement learning.
- **[Natasha Jaques](https://natashajaques.ai/)**: University of Washington / Google DeepMind; social reinforcement learning.
- **[Marco Baroni](https://www.icrea.cat/community/icreas/23751/marco-baroni/)**: ICREA and Universitat Pompeu Fabra; research on emergent communication among neural agents and language-mediated cooperation.
- **[Angeliki Lazaridou](https://angelikilazaridou.github.io/)**: Research on emergent multi-agent communication, grounded language learning, and communication with humans in referential games.
- **[Igor Mordatch](https://www2.eecs.berkeley.edu/Faculty/Homepages/mordatch.html)**: UC Berkeley lecturer; research on multi-agent reinforcement learning, grounded emergent communication, and language-model debate.
- **[Karl Tuyls](https://www.imec-int.com/en/articles/meet-imec-fellow-karl-tuyls)**: Imec fellow and CTO AI; research on multi-agent AI, game theory, reinforcement learning, and learning in cooperative and competitive environments.
- **[Eugene Vinitsky](https://www.eugenevinitsky.com/)**: New York University; multi-agent reinforcement learning at scale.
- **[Dylan Hadfield-Menell](https://people.csail.mit.edu/dhm/)**: MIT CSAIL; cooperative inverse reinforcement learning and alignment.
- **[Stuart Russell](https://people.eecs.berkeley.edu/~russell/)**: UC Berkeley; directs CHAI, on assistance games and provably beneficial AI.
- **[Christian Schroeder de Witt](https://wittlab.ai/)**: UCL Computer Science and UCL AI Centre; multi-agent security and covert communication.
- **[Noah D. Goodman and CoCoLab](https://cocolab.stanford.edu/)**: Stanford University’s Computation & Cognition Lab studies language, reasoning about other minds, and the computational basis of cognition. Methods include probabilistic programming and Bayesian modeling. Goodman is the lab’s principal investigator.
- **[Max Kleiman-Weiner](http://faculty.washington.edu/maxkw/)**: University of Washington; computational models of cooperation and social learning.

- **[Shimon Whiteson and WhiRL](https://whirl.cs.ox.ac.uk/pages/research.html)**: Research on cooperative multi-agent reinforcement learning, including value factorization, credit assignment, exploration, and learned communication. WhiRL became part of BOLD in 2026.
- **[Peter Stone and LARG](https://www.cs.utexas.edu/~pstone/research.shtml)**: The Learning Agents Research Group studies multiagent learning, ad hoc teamwork, autonomous agents, and robot soccer.
- **[Josiah Hanna and Prediction and Action Lab](https://pages.cs.wisc.edu/~jphanna/)**: University of Wisconsin–Madison; research on reinforcement learning, data-efficient robot learning, and multi-agent coordination in robot soccer. Hanna leads the lab and advises the university’s RoboCup team.
- **[Boyuan Chen and General Robotics Lab](https://deeptech.duke.edu/profile/boyuan-chen/)**: Duke University; research on robotics, machine learning, and human–AI teaming, including the CREW platform for interactive human–agent studies. Chen directs the lab.
- **[Kiril Solovey and Multi-Robot Systems Lab](https://mrstechnion.github.io/)**: Technion; research on planning, control, and coordination for individual robots and multi-robot teams, with applications in autonomous mobility and disaster relief. Solovey leads the lab.
- **[Stefano V. Albrecht](https://agents-lab.org/stefano-albrecht/)**: Leads the Autonomous Agents Research Group at Nanyang Technological University, studying multi-agent interaction, reinforcement learning, game theory, and decision-making under uncertainty.
- **[Ronen Brafman](https://cris.bgu.ac.il/en/persons/ronen-brafman/)**: Ben-Gurion University; research on multi-agent and distributed planning, decision-theoretic planning, reinforcement learning, preference modeling, and robotics.
- **[Carmel Domshlak](https://cyber.technion.ac.il/faculty-members/)**: Technion; research on automated planning, sequential decision-making, multi-agent system design, and planning complexity.
- **[Frans A. Oliehoek](https://www.tudelft.nl/en/staff/f.a.oliehoek/)**: Research on interactive learning, planning under uncertainty, and multiagent systems.
- **[Matthijs Spaan](https://www.tudelft.nl/en/staff/m.t.j.spaan/)**: TU Delft; research on multi-agent planning and learning under uncertainty, including decentralized POMDPs, ad hoc teamwork, and reinforcement learning.
- **[Christopher Amato](https://www.khoury.northeastern.edu/people/chris-amato/)**: Research on planning and reinforcement learning in partially observable multi-agent and multi-robot systems.
- **[Chongjie Zhang](https://engineering.washu.edu/faculty/Chongjie-Zhang.html)**: Research on deep reinforcement learning, multi-agent collaboration, and human–AI interaction.
- **[Yaodong Yang](https://yangyaodong.com/)**: Research on reinforcement learning, multi-agent systems, game theory, and alignment, including cooperative learning, self-play, and opponent modeling.
- **[Michael Bowling](https://www.amii.ca/people/michael-bowling)**: Research on multiagent learning, planning, and imperfect-information games, including computer poker.

- **[Shariq Iqbal](https://shariqiqbal2810.github.io/about.html)**: Research on structured cooperative multi-agent reinforcement learning, including generalization, learning efficiency, and subtask decomposition.
- **[Bei Peng](https://beipeng.github.io/)**: University of Sheffield; research on deep reinforcement learning, multi-agent systems, interactive machine learning, and curriculum learning.
- **[Jiachen Yang](https://sites.google.com/view/jiachen-yang/)**: Simular co-founder; research on multi-agent deep reinforcement learning, including learned incentives, cooperative skill discovery, and adaptive mesh refinement.

### LLM collaboration researchers

- **[Qingyun Wu](https://qingyun-wu.github.io/)**: Research on multi-agent LLM systems and automated machine learning; contributor to AutoGen and FLAML.
- **[Chi Wang](https://github.com/sonichi)**: Research and open-source development on agent collaboration and automated model selection, including AutoGen, AG2, and FLAML.
- **[Guohao Li](https://ghli.org/)**: Research on communicative agents, embodied AI, and graph learning; founder and core lead of CAMEL-AI.
- **[Weize Chen](https://weizechen.com/)**: Research on LLM agent communication, cooperation, and self-evolution; contributor to AgentVerse and Internet of Agents.
- **[Cheng Yang](https://yangchengbupt.github.io/)**: Research on LLM collaboration and graph learning; contributor to AgentVerse, Internet of Agents, and MacNet.
- **[Diyi Yang and Stanford SALT Lab](https://saltlab.stanford.edu/)**: Research on socially aware language technologies and human–agent collaboration, including DyLAN and CollabSkill.

### Self-play and negotiation researchers

- **[Tuomas Sandholm](https://www.cs.cmu.edu/~sandholm/)**: Carnegie Mellon University; research on computational game solving, automated negotiation, and mechanism design. His work on imperfect-information games includes Libratus and Pluribus.
- **[David Silver](https://www.davidsilver.uk/)**: University College London and Ineffable Intelligence; research on reinforcement learning, self-play, and search, including AlphaGo, AlphaZero, and Neural Fictitious Self-Play.
- **[Noam Brown](https://noambrown.com/)**: OpenAI; self-play, search, and strategic reasoning (CICERO).
- **[Tim Baarslag](https://homepages.cwi.nl/~baarslag/)**: CWI, Eindhoven University of Technology, and Utrecht University; automated negotiation, cooperative AI, and the ANAC competition.

<a id="cooperative-agents-and-robustness-researchers"></a>

### Agent safety and social intelligence researchers

- **[Michael Fisher](https://tas.ac.uk/spotlight-on-michael-fisher/)**: University of Manchester; research on verification, safety, ethics, and trustworthiness of autonomous systems.
- **[Clare Dixon](https://research.manchester.ac.uk/en/persons/clare.dixon/)**: University of Manchester; research on formal verification of robotics and autonomous systems, model checking, and theorem proving for temporal and modal logics.
- **[Marta Kwiatkowska](https://www.cs.ox.ac.uk/marta.kwiatkowska/)**: University of Oxford; emeritus professor researching probabilistic verification, strategy synthesis, and stochastic-game models, including PRISM and PRISM-games.
- **[David Parker](https://www.cs.ox.ac.uk/people/david.parker/home.html)**: University of Oxford; research on probabilistic verification, robust decision-making, and verification of multi-agent systems using stochastic games.
- **[Audun Jøsang](https://www.mn.uio.no/ifi/english/people/aca/josang/index.html)**: University of Oslo; research on trust and reputation systems and reasoning under uncertainty with Subjective Logic.
- **[Virginia Dignum](https://www.umu.se/en/staff/virginia-dignum/)**: Umeå University; research on responsible AI, formal models of agent organizations and social interaction, and human–agent teamwork.
- **[Maarten Sap](https://maartensap.com/)**: Carnegie Mellon University / Allen Institute for AI; social intelligence in language agents (SOTOPIA).
- **[Mert Cemri](https://people.eecs.berkeley.edu/~mert_cemri/)**: UC Berkeley; multi-agent failure taxonomy (MAST).
- **[Sara Fish](https://sarafish.com/)**: Harvard University; algorithmic collusion among LLM agents.
- **[Emilio Calvano](https://emiliocalvano.wixsite.com/emiliocalvano)**: LUISS / Toulouse School of Economics; algorithmic pricing and collusion.

- **[Adam Gleave](https://www.gleave.me/)**: FAR AI; multi-agent robustness and adversarial policies.
- **[Sheila McIlraith](https://www.cs.toronto.edu/~sheila/)**: University of Toronto; theory of mind for cooperative agents.
- **[Susmit Jha](https://www.darpa.mil/about/people/susmit-jha)**: DARPA; research on trustworthy and steerable generative AI, controllable multi-agent systems, and adversarial robustness.

### Computational social science researchers

- **[Paul Resnick](https://presnick.github.io/)**: University of Michigan School of Information; research on social computing, reputation systems, recommender systems, and online communities.
- **[Scott E. Page](https://lsa.umich.edu/cscs/people/core-faculty/spage.html)**: University of Michigan; research on diversity in complex social systems, collective intelligence, and institutional design.

- **[Iyad Rahwan](https://www.rahwan.me/)**: Max Planck Institute for Human Development; machine behavior and cooperative AI.

- **[Joanna J. Bryson](https://www.hertie-school.org/en/research/faculty-and-researchers/profile/person/bryson)**: Hertie School; Professor of Ethics and Technology, researching technology’s effects on human cooperation and the governance of AI and digital systems.
- **[Andrea Baronchelli](https://www.andreabaronchelli.com/)**: City St George's, University of London; emergence of social conventions in human and LLM populations.

### Human–AI collaboration and crowdsourcing researchers

- **[Thomas W. Malone](https://cci.mit.edu/malone/)**: MIT Sloan School of Management; founding director of the MIT Center for Collective Intelligence. Research on collective-intelligence measurement, organizational coordination, and combinations of human and machine intelligence.
- **[Jessica Hullman and Epistemic Decisions Lab](https://www.hullmanlab.northwestern.edu/)**: Northwestern University; research on statistical foundations for multi-agent decisions, human–AI complementarity, explanations, and uncertainty. Hullman directs the lab.
- **[Nancy Cooke](https://search.asu.edu/profile/559491)**: Arizona State University; emerita researcher on team cognition, human–robot teaming, situation awareness, and coordination under unexpected events. Senior scientific advisor to ASU’s Center for Human, AI, and Robot Teaming.
- **[Nathan McNeese and CU-CHAI](https://www.clemson.edu/centers-institutes/cu-chai/people.html)**: Clemson University; research on human–AI interaction, collaboration, teamwork, and collaborative technologies. McNeese directs the Center for Human-AI Interaction, Collaboration, and Teaming.
- **[Kevin Crowston](https://crowston.syr.edu/)**: Syracuse University School of Information Studies; research on organizational coordination, data science teamwork, citizen science, and AI-supported work.
- **[Abdullah Almaatouq](https://mitsloan.mit.edu/faculty/directory/abdullah-almaatouq)**: MIT Sloan School of Management; research on cooperation, coordination, and collective intelligence in teams, committees, crowds, markets, and elections, including human–AI collaboration.
- **[Anita Williams Woolley](https://scholars.cmu.edu/418-anita-woolley/about)**: Carnegie Mellon University’s Tepper School of Business; research on collective intelligence in human teams and human–computer collaboration, including AI support for distributed teamwork.
- **[Pierre Dillenbourg](https://people.epfl.ch/pierre.dillenbourg)**: EPFL, professor emeritus; research on computer-supported collaborative learning and work, interactive learning technologies, and human–computer interaction.
- **[Gerry Stahl](https://drexel.edu/cci/about/directory/S/Stahl-Gerry/)**: Drexel University, professor emeritus; research on computer-supported collaborative learning, cooperative work, human–computer interaction, and collaboration theory.

- **[Robert L. Goldstone](https://psych.indiana.edu/directory/faculty/goldstone-robert.html)**: Indiana University Bloomington; research on collective behavior, decision-making, and computational models of human cognition. His laboratory combines human experiments with computational modeling.
- **[Mirta Galesic and Collective Minds](https://csh.ac.at/mirta-galesic/)**: Complexity Science Hub, Vienna; Galesic co-leads the group with Henrik Olsson. Research combines computational models, group experiments, and observational data to study social learning, collective problem solving, opinion dynamics, and collective adaptation.

- **[Damon Centola and Network Dynamics Group](https://www.asc.upenn.edu/people/faculty/damon-centola-phd)**: University of Pennsylvania; research on social networks, collective intelligence, and behavior change. The group uses online human experiments to study how interaction patterns affect information aggregation, social conventions, and collective behavior.

- **[Michael Macy and Social Dynamics Laboratory](https://sociology.cornell.edu/michael-macy)**: Cornell University; computational social science research using models, online human experiments, and digital traces. Topics include cooperation in social dilemmas, collective action, social contagion, and opinion polarization.
- **[Aniket Kittur](https://www.hcii.cmu.edu/people/aniket-kittur)**: Carnegie Mellon University; research on AI-augmented cognition, group sensemaking, and collective intelligence.
- **[Catholijn M. Jonker](https://www.catholijnjonker.nl/)**: TU Delft and Leiden University; research on human–agent teamwork, automated negotiation, negotiation support, and hybrid intelligence.
- **[Kobi Gal](https://datasciencelab.ise.bgu.ac.il/bio.html)**: Ben-Gurion University of the Negev and the University of Edinburgh; research on multi-agent collaboration, human–computer decision-making, human-in-the-loop AI, and negotiation.
- **[Jeffrey P. Bigham](https://www.cs.cmu.edu/~jbigham/bio.html)**: Carnegie Mellon University; research on interactive systems combining machine learning and real-time crowdsourcing, including accessibility, dialogue systems, and support for crowd workers.

- **[Ana Paiva](https://ana-paiva.com/)**: Instituto Superior Técnico, University of Lisbon, and INESC-ID; research on autonomous social agents and robots that interact and collaborate with humans.

### Robotics and distributed control researchers

- **[Marco Dorigo and IRIDIA](https://iridia.ulb.ac.be/~mdorigo/HomePageDorigo/)**: Université libre de Bruxelles; research on swarm intelligence, ant colony optimization, and decentralized coordination of robot swarms inspired by social insects.

- **[Jacob Beal](https://jakebeal.github.io/)**: Research on engineered self-organization, aggregate and spatial computing, and collective behavior through local interactions.

- **[M. Bernardine Dias](https://www.cs.cmu.edu/~mbdias/)**: Research on market-based multirobot coordination and task allocation with interrelated utilities and constraints. Former faculty member at Carnegie Mellon’s Robotics Institute, November 2003–June 2016.
- **[G. Ayorkor Korsah](https://ashesi.edu.gh/faculty-profile/g-ayorkor-korsah-ph-d/)**: Ashesi University; research on robotics planning, multi-robot coordination, and task allocation with dependencies, including the iTax taxonomy.
- **[Iain D. Couzin](https://www.ab.mpg.de/person/98158)**: Director at the Max Planck Institute of Animal Behavior and professor at the University of Konstanz; studies collective behavior across biological systems, including insect swarms, fish schools, and primate groups.
- **[Irene Giardina](https://sites.google.com/uniroma1.it/irene-giardina)**: Professor of theoretical physics at Sapienza University of Rome; research on collective behavior in biological systems and statistical physics, with the Collective Behaviour in Biological Systems laboratory.
- **[Guy Theraulaz](https://guy-theraulaz.cnrs.fr/)**: CNRS research director at the Centre de Recherches sur la Cognition Animale, Toulouse; studies collective decision-making, division of labor, construction, and motion in animal and human groups, alongside bio-inspired artificial systems.
- **[Lynne E. Parker](https://eecs.utk.edu/people/lynne-parker/)**: Associate vice chancellor emerita at the University of Tennessee, Knoxville; work on distributed multirobot cooperation, fault detection, robot coalitions, and human–robot teaming.
- **[Maja Matarić](https://viterbi.usc.edu/directory/faculty/Mataric/Maja)**: University of Southern California; earlier research on adaptive group behavior and distributed multirobot control and learning. Her current research focuses on socially assistive human–robot interaction.
- **[Francesco Bullo](https://www.engineering.ucsb.edu/people/francesco-bullo)**: University of California, Santa Barbara; research on multi-agent network systems, distributed control, and robotic coordination.
- **[Naomi Ehrich Leonard](https://mae.princeton.edu/people/naomi-ehrich-leonard)**: Princeton University; research on dynamics, control, and learning in networked multi-agent systems, including multi-robot teams and collective animal behavior.
- **[Jeff S. Shamma](https://csl.illinois.edu/directory/faculty/jshamma)**: University of Illinois Urbana-Champaign; research on game theory, decision and control, distributed autonomy, and self-organization in multi-agent systems.
- **[Jason R. Marden](https://web.ece.ucsb.edu/~jrmarden/)**: University of California, Santa Barbara; research on game-theoretic design of distributed multi-agent systems, learning dynamics, coordination, and strategic resource allocation.
- **[Lillian J. Ratliff](https://faculty.washington.edu/ratliffl/)**: University of Washington; research on game theory, multi-agent learning, optimization, and control.
- **[Ali H. Sayed](https://people.epfl.ch/ali.sayed?lang=en)**: EPFL; full professor leading the Adaptive Systems Laboratory, with research on adaptation and learning, adaptive networks, multi-agent systems, and distributed optimization.
- **[Angelia Nedić](https://faculty.engineering.asu.edu/nedich/)**: Arizona State University; research on distributed multi-agent optimization, networked systems dynamics, and equilibrium problems.
- **[Alex Olshevsky](https://www.bu.edu/eng/profile/alexander-olshevsky/)**: Boston University; research on distributed optimization for machine learning, control of networked multi-agent systems, and reinforcement learning.
- **[Ali Jadbabaie](https://engineering.mit.edu/people/ali-jadbabaie-2)**: MIT; research on multi-agent coordination and control, distributed optimization, network science, and network economics.
- **[Jorge Cortés](https://jacobsschool.ucsd.edu/node/3286)**: University of California, San Diego; research on cooperative control, network optimization, distributed decision-making, and multi-agent coordination in robotic, transportation, and power networks.
- **[Sonia Martínez](https://jacobsschool.ucsd.edu/faculty/profile?id=239)**: University of California, San Diego; research on distributed motion coordination, robotic-network deployment and formation control, distributed estimation, and cooperative robot localization.
- **[Wei Ren](https://coven.engr.ucr.edu/about/people)**: University of California, Riverside; research on distributed control and networked control systems, including consensus and coordination in multi-agent networks.
- **[Richard M. Murray](https://www.cms.caltech.edu/people/murray)**: California Institute of Technology; research on feedback control of networked systems and autonomy, with foundational work on multi-agent consensus and cooperative vehicle formations.
- **[Mehran Mesbahi](https://mehran-mesbahi.github.io/)**: University of Washington; research on distributed estimation and filtering, synchronization, distributed task allocation, and multi-agent robotics, with applications to aerospace and robotic systems.
- **[Takeshi Hatanaka](https://hatanakalab.wixsite.com/website/faculty)**: Institute of Science Tokyo; research on networked robotics, distributed decision-making in cyber-physical-human systems, and human–robot collaboration.
- **[Nora Ayanian](https://vivo.brown.edu/display/nayanian)**: Brown University; directs the Automatic Coordination of Teams Lab, with research on multi-robot task assignment, path planning, and control from high-level specifications.
- **[Mac Schwager](https://profiles.stanford.edu/mac-schwager)**: Stanford University; research on distributed control, sensing, and learning in multi-robot systems, including coordinated control and multi-robot manipulation.
- **[Magnus Egerstedt](https://www.cecs.uci.edu/people/magnus-egerstedt/)**: Research on control and coordination of multi-robot systems, mobile sensor networks, and cyber-physical systems. Moved from UC Irvine to UNC–Chapel Hill as provost in March 2026; the linked UCI research profile predates that move.

- **[Michael Rubenstein](https://users.cs.northwestern.edu/~mrubenst/)**: Northwestern University; research on control and design of multi-robot systems, swarm shape formation, and modular robotics.

- **[Heiko Hamann](https://heikohamann.de/)**: University of Konstanz; research on swarm robotics, bio-hybrid systems, human–swarm interaction, robot-controller synthesis, and modeling of collective systems.

### Research labs and groups

- **[British Open-ended Learning and Discovery (BOLD)](https://eng.ox.ac.uk/news/british-open-ended-learning-and-discovery-lab-festival-launches)**: An Oxford-led lab combining FLAIR, WhiRL, DARK, LASP, and AIRL across Oxford, UCL, and Imperial College London. Research includes population-based optimization, decentralized model training, and embodied learning.
- **[Foundations of Cooperative AI Lab (FOCAL)](https://www.cs.cmu.edu/~focal/)**: Vincent Conitzer’s lab develops game-theoretic foundations for cooperation among autonomous AI agents.
- **[Electronic Marketplaces Laboratory](https://www.cs.cmu.edu/~amem/)**: Tuomas Sandholm’s Carnegie Mellon University group studies equilibrium computation, automated negotiation, market design, combinatorial auctions, and AI for imperfect-information games.
- **[MIT Center for Collective Intelligence](https://mitsloan.mit.edu/faculty/centers-initiatives)**: Cross-disciplinary MIT research on groups of people and computers, including scientific models, empirical studies, and the design of collectively intelligent systems. The link opens MIT Sloan’s centers directory.
- **[Centre for Decision Research and Experimental Economics (CeDEx)](https://www.nottingham.ac.uk/cedex/)**: A University of Nottingham group studying human decision-making through theory and experiments. Its cooperation research examines social dilemmas, incentives, reciprocity, norms, and rule following.

- **[Chair in Game Theory and Management](https://chairetheoriedesjeux.hec.ca/en/)**: An HEC Montréal research chair listed as a GERAD research team. It studies dynamic games, cooperation among agents with conflicting objectives, and equilibrium algorithms, with applications to distribution networks, supply chains, energy, and the environment.
- **[Prorok Lab](https://www.proroklab.org/)**: Research on decentralized robot coordination, learned communication, multi-agent reinforcement learning, and collective intelligence; develops VMAS and other multi-robot research tools.
- **[Adaptive Systems Laboratory (EPFL)](https://asl.epfl.ch/)**: Ali H. Sayed’s laboratory studies adaptation and learning theories, statistical inference, network science, and multi-agent networks.
- **[Alcherio Martinoli and DISAL](https://www.epfl.ch/labs/disal/people/team/alcheriomartinoli/)**: EPFL’s Distributed Intelligent Systems and Algorithms Laboratory studies the design, control, modeling, and optimization of distributed systems, including multi-robot teams, sensor and actuator networks, and intelligent vehicles. Martinoli directs the lab.
- **[Roderich Groß and RCPS Lab](https://www.informatik.tu-darmstadt.de/rcps/rcps_menu/index.en.jsp)**: TU Darmstadt’s Resilient Cyber-Physical Systems group studies information processing in distributed robot systems, including robot swarms and reconfigurable modular robots. Groß leads the lab.
- **[Radhika Nagpal’s Self-Organizing Swarms & Robotics Lab](https://ssr.princeton.edu/research)**: A Princeton University group studying decentralized coordination, collective construction, bio-inspired robot collectives, and underwater robot swarms.


- **[Collective Embodied Intelligence Lab](https://www.duffield.cornell.edu/people/kirstin-hagelskjaer-petersen/)**: Kirstin Petersen’s Cornell University group studies the design and coordination of robot collectives, including autonomous construction, human-swarm interaction, and soft robots.

- **[Sabine Hauert’s lab](https://hauertlab.com/research/)**: A University of Bristol group studying swarm engineering, including robot coordination for logistics and environmental monitoring, expressive swarms, and human supervisory control.
- **[Spring Berman and the Autonomous Collective Systems Laboratory](https://faculty.engineering.asu.edu/acs/)**: An Arizona State University group studying the modeling, analysis, and scalable control of multi-robot systems, with connections to biological collective behavior. Berman directs the lab.
- **[Kumar Robotics](https://kumarrobotics.org/)**: A group within Penn’s GRASP laboratory studying autonomous ground and aerial robots, bio-inspired collective behavior, and robot swarms.
- **[Daniela Rus and Distributed Robotics Laboratory](https://www.csail.mit.edu/research/distributed-robotics-laboratory)**: MIT CSAIL; research on networked, distributed, and collaborative robotics. Topics include algorithms for collaborating machines and people, perception, planning, and control.
- **[Luca Carlone and SPARK Lab](https://web.mit.edu/sparklab/)**: MIT; research on perception, estimation, distributed optimization, and navigation for single- and multi-robot systems.
- **[Jonathan P. How and Aerospace Controls Laboratory](https://acl.mit.edu/)**: MIT; research on distributed planning and control for multiple autonomous vehicles, including decision-making under uncertainty, task assignment, estimation, and navigation.
- **[Javier Alonso-Mora and Autonomous Multi-robots Laboratory](https://www.tudelft.nl/en/staff/j.alonsomora/)**: TU Delft; research on navigation, motion planning, learning, and control for multi-robot systems interacting with other robots and humans in dynamic and uncertain environments.
- **[Wolfgang Hönig and Intelligent Multi-Robot Coordination Lab](https://imrclab.github.io/)**: A TU Berlin group studying coordinated robot teams through search, optimization, and machine learning, with an emphasis on aerial robots in congested environments. Hönig leads the lab.
- **[Robotic Embedded Systems Laboratory (RESL)](https://uscresl.org/)**: A University of Southern California group studying multi-robot systems and networked robots, with an emphasis on planning, optimization, and environmental monitoring.
- **[Multi-robot Systems (MRS) group](https://mrs.fel.cvut.cz/)**: A Czech Technical University in Prague group studying multi-robot motion planning, communication, coordination, and stabilization, including aerial robot swarms.

- **[GAMMA Robotics](https://umd-gamma-robotics.github.io/index.html)**: A University of Maryland group with faculty Dinesh Manocha and Ming C. Lin. Its multi-agent research includes crowds, social navigation, swarms, traffic, and autonomous driving, alongside robot learning, simulation, and motion planning.
- **[Center for Human-Compatible Artificial Intelligence (CHAI)](https://humancompatible.ai/)**: Research on beneficial AI, including learning when autonomous agents should act or request expert assistance.
- **[MARBLE](https://edinburgh-rl.github.io/)**: Edinburgh’s Multi-Agent, Reinforcement, Behavior and Learning interest group, formerly the Autonomous Agents Research Group; organizes research talks and reading-group meetings.

- **[Centre for Language Evolution](https://cle.ppls.ed.ac.uk/)**: University of Edinburgh research on iterated learning and cultural transmission through laboratory studies, computational simulation, and mathematical modeling. This is adjacent research on the origins and evolution of human language.

- **[Department of Collective Behavior (MPI-AB)](https://www.ab.mpg.de/couzin)**: Iain Couzin’s group at the Max Planck Institute of Animal Behavior studies collective animal behavior through experiments and theoretical models, including information transfer and coordinated group action.

- **[IIIA-CSIC Multiagent Systems group](https://www.iiia.csic.es/es/research/grupos-de-investigacion/sistemas-multiagente/)**: Research on computational negotiation, coordination and organization, trust and reputation, optimization, and human-centered multi-agent systems.

- **[LIP6 Multiagent Systems Group (SMA)](https://sma.team.lip6.fr/)**: A Sorbonne Université–CNRS group studying multi-agent coordination, negotiation, deliberation, simulation, and agent programming languages and platforms.
- **[CRIL](https://www.cril.univ-artois.fr/axes/connaissances/)**: A joint Université d’Artois–CNRS laboratory in Lens, France, with research on multi-agent reasoning, belief revision and merging, computational argumentation, and collective decision-making.

- **[Frank Dignum and Socially aware AI](https://www.umu.se/en/research/groups/socially-aware-ai/)**: A Umeå University group studying computational models of norms, practices, and organizations, with applications in social simulation, chatbots, and social robotics.

- **[Pervasive Software Lab](https://pslab-unibo.github.io/)**: A University of Bologna group studying aggregate computing, multi-agent systems engineering, simulation, and digital twins, with tools including Alchemist and Protelis.
- **[TU Delft Sequential Decision Making](https://research.tudelft.nl/en/organisations/sequential-decision-making/)**: Research on planning and reinforcement learning under uncertainty, including multiagent planning, interactive learning, and coordination.
- **[Intelligent Systems Lab (ISLa)](https://isla-lab.github.io/)**: A University of Verona group studying multi-agent coordination, reinforcement learning, planning under uncertainty, and multi-agent path finding.
- **[DFKI Agents and Simulated Reality](https://www.dfki.de/en/web/research/research-departments/agents-and-simulated-reality)**: Research on distributed and hybrid planning, model-driven multiagent systems, semantic technologies, and coordination of data and services.
- **[BIGAI Multi-Agent System research](https://eng.bigai.ai/research-direction/mas/)**: Research on multi-agent reinforcement learning, cooperation in social dilemmas, social simulation, mechanism design, and agent-system evaluation.

- **[AI and Autonomy Lab](https://cis.unimelb.edu.au/research/artificial-intelligence/research/agentlab)**: A University of Melbourne group studying multi-agent programming and planning languages, joint task achievement, and human–agent collaboration.

## Funders, programs & RFPs

- **[Cooperative AI Foundation](https://www.cooperativeai.com/foundation)**: A charitable foundation, backed by a philanthropic commitment from Macroscopic Ventures, that funds research aimed at improving the cooperative intelligence of advanced AI systems.
- **[Cooperative AI PhD Fellowship 2027](https://www.cooperativeai.com/phd-fellowship/2027)**: One year of conference, compute, wellbeing, and productivity support for current PhD students or students starting in 2027 whose research concerns multi-agent cooperation involving AI systems. The call excludes tuition funding and living stipends. Application deadline: December 20, 2026, at 23:59 Anywhere on Earth.
- **[Schmidt Sciences: AI Agents](https://www.schmidtsciences.org/ai-agents/)**: A pilot program supporting academic and nonprofit researchers studying how multiple AI agents communicate and coordinate with one another.
- **[DICE: Decentralized Artificial Intelligence through Controlled Emergence (DARPA)](https://www.darpa.mil/research/programs/decentralized-artificial-intelligence-through-controlled-emergence)**: A DARPA program developing theory and algorithms for decentralized coordination and local inference control among collectives of heterogeneous AI agents.
- **[MATHBAC: Mathematics of Boosting Agentic Communication (DARPA)](https://www.darpa.mil/research/programs/mathbac)**: A 2026 DARPA program developing mathematical frameworks to design and provide guarantees for communication protocols among collectives of AI agents.
- **[Macroscopic Ventures](https://macroscopic.org/grants)**: A grantmaker and impact investor supporting cooperative AI and work to reduce risks from advanced AI. Its grantees include the Cooperative AI Foundation.
- **[Schmidt Sciences: Science of Trustworthy AI](https://www.schmidtsciences.org/trustworthy-ai/)**: A Schmidt Sciences program funding technical research to understand, predict, and control risks from frontier AI systems, including a research aim on multi-agent risks.
- **[ARIA: Safeguarded AI](https://aria.org.uk/opportunity-spaces/trust-everything-everywhere/safeguarded-ai)**: A UK Advanced Research and Invention Agency programme developing assurance tools for fleets of AI agents to model and verify critical cyber and cyber-physical systems.
- **[ARIA: Scaling Trust](https://aria.org.uk/opportunity-spaces/trust-everything-everywhere/scaling-trust)**: A UK Advanced Research and Invention Agency programme funding infrastructure and fundamental research for secure coordination among AI agents across digital and physical systems. Its tracks cover an adversarial evaluation arena, open-source coordination tooling, and theoretical foundations for security.
- **[Horizon Europe: Next-Generation AI Agents for Real-World Applications in the Apply AI sectors](https://hadea.ec.europa.eu/news/horizon-europe-digital-call-2026-7-proposals-funded-2026-08-31_en)**: The 2026 research topic HORIZON-CL4-2026-05-DIGITAL-EMERGING-02 supports agent planning, memory, reasoning, and decentralized multi-agent coordination. This call closed on April 15, 2026; the linked HaDEA notice reports its evaluation outcome.
- **[Coefficient Giving: Navigating Transformative AI](https://coefficientgiving.org/funds/navigating-transformative-ai/)**: The fund (from the grantmaker formerly named Open Philanthropy) supporting technical safety, governance, and field-building work on risks from transformative AI.
- **[Cooperative AI Foundation: Research Grants 2025](https://www.cooperativeai.com/grants/2025)**: A closed call for research proposals on cooperation-relevant capabilities and propensities in AI systems.
- **[Foresight Institute: AI for Science & Safety Nodes](https://foresight.org/grants/ai-science-safety-nodes-rfp/)**: A request for proposals on local compute, coordination and accountability, and AI-driven science. The deadline was October 31, 2026.
- **[NSF: Safe Learning-Enabled Systems](https://www.nsf.gov/funding/opportunities/safe-learning-enabled-systems)**: An archived US National Science Foundation funding opportunity for research on the safety of learning-enabled systems, run in partnership with Open Philanthropy and Good Ventures.

## Workshops, venues & communities

### Conferences and journals

- **[AAMAS (via IFAAMAS)](https://www.ifaamas.org/)**: The International Foundation for Autonomous Agents and Multiagent Systems sponsors the annual AAMAS conference for agents and multi-agent systems research. The [2026 edition](https://cyprusconferences.org/aamas2026/) was held in Paphos, Cyprus.

- **[Autonomous Agents and Multi-Agent Systems](https://link.springer.com/journal/10458)**: IFAAMAS’s official journal publishes foundational, theoretical, and applied research on autonomous agents and multi-agent systems.

- **[EUMAS](https://euramas.github.io/eumas2026/)**: The European Conference on Multi-Agent Systems provides a forum for theoretical and applied research on autonomous agents and multi-agent systems.

- **[PRIMA](https://link.springer.com/conference/prima)**: The International Conference on Principles and Practice of Multi-Agent Systems publishes research on multi-agent foundations, methods, and applications.

- **[Distributed Artificial Intelligence (DAI)](https://adai.ai/index.html)**: A conference series on distributed AI, including multi-agent systems, distributed learning, and computational game theory.

- **[PAAMS](https://paams.net/)**: The International Conference on Practical Applications of Agents and Multi-Agent Systems presents research on applying, validating, and deploying agent-based models, methods, and technologies.

- **[ICAART](https://icaart.scitevents.org/)**: The International Conference on Agents and Artificial Intelligence covers agent architectures, communication, coordination, negotiation, multi-agent systems, and distributed problem solving.

- **[COORDINATION](https://www.discotec.org/2026/coordination.html)**: The International Conference on Coordination Models and Languages studies models, languages, architectures, and tools for distributed coordination, including agent systems, swarms, and collective intelligence.

- **[Swarm Intelligence](https://link.springer.com/journal/11721)**: A journal on decentralized coordination, self-organization, and collective behavior, including biological collectives, swarm robotics, ant colony optimization, and particle swarm optimization.

- **[Adaptive Behavior](https://isab.org/journal/)**: An interdisciplinary journal on adaptive behavior in biological and autonomous artificial systems, including collective and social behavior, communication, signaling, and decision-making. The International Society for Adaptive Behavior’s page links to the journal.

- **[Artificial Life (journal)](https://alife.org/publications/)**: The International Society for Artificial Life’s official journal, published by MIT Press. Its research includes stigmergy and artificial collective intelligence, with connections to swarm robotics and distributed systems.

- **[Autonomous Robots](https://link.springer.com/journal/10514)**: A journal on computational methods for autonomous robotic systems, including multi-robot systems, learning and adaptation, planning, and sensing.

- **[Robotics and Autonomous Systems](https://shop.elsevier.com/journals/robotics-and-autonomous-systems/0921-8890)**: An Elsevier journal affiliated with the Intelligent Autonomous Systems Society. It publishes theoretical, computational, and experimental work on autonomous robotics, including symbolic and sensory control and learning.

- **[IEEE Transactions on Robotics (T-RO)](https://www.ieee-ras.org/publications/t-ro/)**: A robotics journal covering theory, design, algorithms, and experiments, including networked robots, cooperative manipulation, and multiple mobile robot systems.

- **[IEEE Transactions on Control of Network Systems (TCNS)](https://www.ieeecss.org/publication/transactions-control-network-systems)**: A journal on distributed and networked decision and control systems, including multi-agent coordination, distributed learning and optimization, collective behavior, and control with communication constraints.

- **[The International Journal of Robotics Research (IJRR)](https://journals.sagepub.com/home/ijr)**: A multidisciplinary robotics journal publishing research on planning, perception, control, and robot systems, including multi-robot task allocation and coordination.

- **[Collective Intelligence (journal)](https://journals.sagepub.com/home/col)**: An open-access journal co-published by Sage and ACM, in collaboration with Nesta, on collective intelligence and performance across disciplines and scales.

- **[International Journal of Computer-Supported Collaborative Learning](https://link.springer.com/journal/11412)**: An official ISLS journal on technology-supported collaborative learning, including interaction analysis, learning-environment design, and group knowledge building. Its scope includes AI agents supporting human groups’ learning.

- **[Experimental Economics](https://www.cambridge.org/core/journals/experimental-economics/information/about-this-journal)**: The Economic Science Association’s journal for laboratory and field experiments on economic behavior, institutions, and decision-making. Its scope includes methodological studies and replications.

- **[Judgment and Decision Making](https://www.cambridge.org/core/journals/judgment-and-decision-making/information/about-this-journal)**: A Cambridge University Press journal of the Society for Judgment and Decision Making and the European Association for Decision Making. Its broad human-judgment scope includes research on collective decisions, advice taking, and structured groups.

- **[Journal of Economic Interaction and Coordination](https://link.springer.com/journal/11403/aims-and-scope)**: A journal on emergent phenomena and collective behavior in economic and social systems, including multi-agent models, heterogeneous-agent markets, adaptive agents, evolutionary games, and collective decisions.

- **[Journal of Artificial Societies and Social Simulation (JASSS)](https://www.jasss.org/JASSS.html)**: An interdisciplinary journal on understanding social processes through computer simulation, including agent-based models.

- **[Computational and Mathematical Organization Theory](https://link.springer.com/journal/10588)**: A journal on computational and mathematical approaches to organizations and society. Its scope includes coordination, cooperation, social networks, complex adaptive systems, and organizations of intelligent agents. It publishes theoretical work, model validation, and computational applications.

- **[International Conference on Advances in Social Networks Analysis and Mining (ASONAM)](https://asonam.cpsc.ucalgary.ca/)**: An interdisciplinary conference on social-network analysis and mining. Topics include network science, AI applied to social networks, agent-based social simulation, and multi-agent network modeling.

- **[The Knowledge Engineering Review](https://maxapress.com/ker)**: An AI journal publishing surveys, tutorials, and analyses, including work on agent systems, negotiation, and knowledge representation. Its current collections include memory-augmented LLM agents and multi-agent coordination. Published by Maximum Academic Press from volume 41 in 2026; earlier volumes remain on Cambridge Core.

- **[Journal of Artificial Intelligence Research (JAIR)](https://www.jair.org/)**: An open-access AI journal covering agents and multi-agent systems, planning, reasoning, learning, and uncertainty.

- **[Artificial Intelligence](https://aij.ijcai.org/)**: A general AI journal publishing research on multi-agent learning, agent modelling, reasoning, planning, and strategic interaction.

- **[Journal of Machine Learning Research (JMLR)](https://jmlr.org/)**: An open-access journal for machine-learning theory and methods, including multi-agent learning.

- **[Social Choice and Welfare](https://link.springer.com/journal/355)**: An interdisciplinary journal on welfare economics, collective choice, and strategic interaction. Topics include voting, preference aggregation, fairness, coalition formation, mechanism design, matching, and computational social choice.

- **[Games and Economic Behavior](https://shop.elsevier.com/journals/games-and-economic-behavior/0899-8256)**: A general-interest journal on game theory and its applications, including strategic interaction among computer algorithms.

- **[Group Decision and Negotiation Conference (GDN)](https://gdnconference.org/gdn2027/call-for-papers/)**: An annual conference series on group decisions and negotiation, including negotiation support systems, multi-agent systems, software-agent simulation, and human–agent interaction. The link describes the announced 2027 edition.

- **[Group Decision and Negotiation](https://link.springer.com/journal/10726/aims-and-scope)**: A Springer journal published in cooperation with INFORMS and its Group Decision and Negotiation Section. Topics include decision and negotiation support systems, artificial intelligence, applied game theory, social choice, and organizational coordination.

- **[Dynamic Games and Applications](https://link.springer.com/journal/13235)**: A journal on differential, discrete-time, evolutionary, repeated, and stochastic games, with applications in computer science, economics, engineering, and other fields.

- **[International Journal of Game Theory](https://link.springer.com/journal/182)**: A journal publishing methodological, conceptual, and mathematical research on game theory and its applications.

- **[IJCAI](https://ijcai.org/all_proceedings/)**: The International Joint Conference on Artificial Intelligence publishes research across AI, including agent-based and multi-agent systems, agent communication, and computational game theory.

- **[AAAI](https://aaai.org/conference/aaai/)**: The AAAI Conference on Artificial Intelligence publishes theoretical and applied research across AI, including multi-agent learning, planning, and coordination.

- **[NeurIPS](https://neurips.cc/)**: The Conference on Neural Information Processing Systems publishes machine-learning research, including reinforcement learning, decision-making, language models, and human interaction.

- **[ICML](https://icml.cc/)**: The International Conference on Machine Learning includes reinforcement learning, game theory, decision theory, distributed methods, and evaluation.

- **[ICLR](https://iclr.cc/)**: The International Conference on Learning Representations publishes machine-learning research, including reinforcement learning, language models, robotics, autonomy, and planning.

- **[COLT](https://learningtheory.org/colt2026/cfp.html)**: The Conference on Learning Theory publishes theoretical machine-learning research, including game theory and learning, reinforcement learning, online decision-making, and learning under communication constraints.

- **[UAI](https://www.auai.org/uai2026/subject_areas)**: The Conference on Uncertainty in Artificial Intelligence covers learning and reasoning under uncertainty, including game theory, decision theory, influence diagrams, planning, and reinforcement learning. The link describes the 2026 edition’s subject areas.

- **[AISTATS](https://virtual.aistats.org/Conferences/2027/CallForPapers)**: The International Conference on Artificial Intelligence and Statistics covers machine learning and statistical methods, including multi-agent reinforcement learning, game theory, decision theory, and online learning. The link describes the announced 2027 edition.

- **[The Web Conference (WWW)](https://www2027.thewebconf.org/research-track-papers/)**: Research on the Web as a technical and socioeconomic system, including agent-mediated commerce, multi-agent incentives and equilibria, agent interaction networks, and oversight of Web agents. The link describes the announced 2027 research tracks.

- **[ACL](https://www.aclweb.org/portal/acl)**: The Annual Meeting of the Association for Computational Linguistics includes research on AI and LLM agents, dialogue, interactive systems, and human–AI cooperation.

- **[EMNLP](https://2026.emnlp.org/calls/main_conference_papers/)**: The Conference on Empirical Methods in Natural Language Processing includes LLM agents, dialogue and interactive systems, human–AI interaction, and agentic workflows. The link describes the 2026 edition.

- **[NAACL](https://naacl.org/)**: The conference of the Nations of the Americas Chapter of the Association for Computational Linguistics includes language agents, dialogue, reasoning, and human–AI cooperation. Its [2027 call](https://2027.naacl.org/calls/main_conference_papers/) includes a theme on agent communication.

- **[AACL-IJCNLP 2026](https://2026.aaclnet.org/calls/main_conference_papers/)**: The joint fifth Conference of the Asia-Pacific Chapter of the ACL and fifteenth International Joint Conference on Natural Language Processing includes LLM agents, dialogue and interactive systems, and human–AI interaction. The link describes the 2026 joint edition.

- **[COLING](https://2027.coling-iccl.org/calls/main_conference_papers/)**: The International Conference on Computational Linguistics includes agent-based LLM systems, dialogue and interactive systems, reasoning, and human–AI interaction. The link describes the announced 2027 edition.

- **[COLM](https://colm.cc/)**: The Conference on Language Modeling includes language-model interaction, multi-agent learning, reasoning, planning, tool use, and evaluation.

- **[ICAPS](https://www.icaps-conference.org/)**: The International Conference on Automated Planning and Scheduling includes research on distributed and multi-agent planning, scheduling, and plan execution.

- **[SoCS](https://search-conference.org/)**: The International Symposium on Combinatorial Search covers heuristic search and combinatorial optimization, including multi-agent pathfinding, planning, parallel search, and search methods for LLMs.

- **[CPAIOR](https://cpaior.org/)**: The International Conference on the Integration of Constraint Programming, Artificial Intelligence, and Operations Research is an adjacent venue for integrated optimization methods, planning, and scheduling. Its 2026 proceedings include multi-agent train rescheduling.

- **[CP](https://a4cp.org/events/cp-conference-series/)**: The International Conference on Principles and Practice of Constraint Programming covers constraint theory, algorithms, models, and solvers, with applications in planning and scheduling. Its organizer, the Association for Constraint Programming, also provides doctoral programmes, summer schools, and community resources. This is an adjacent constraint-reasoning venue.

- **[Constraints](https://link.springer.com/journal/10601/aims-and-scope)**: A Springer journal on constraint programming, satisfaction, and optimization, with applications including agents, planning, scheduling, resource allocation, and temporal reasoning.

- **[KR](https://kr.org/)**: The International Conference on Principles of Knowledge Representation and Reasoning includes research on reasoning in multi-agent systems, knowledge, beliefs, actions, and change.

- **[Hybrid Human-Artificial Intelligence (HHAI)](https://hhai-conference.org/2026/)**: An international conference series on human–AI collaboration, including co-learning, co-creation, planning, decentralized systems, and responsible interaction. Its scope includes conversational agents, robots, and multi-agent systems.

- **[COMMA](https://comma.csc.liv.ac.uk/)**: The biennial International Conference on Computational Models of Argument covers computational argumentation, including agent dialogue, negotiation, coordination, and coalition formation.

- **[Argument & Computation](https://www.sagepub.com/shop/subscribe-to-a-journal/argument-computation-203921)**: An open-access journal on computational argumentation, including dialogue, argumentation in multi-agent systems, coordination, coalition formation, and argument-based negotiation.

- **[ICAIL](https://icail-vienna-2027.org/call-for-papers/)**: The International Conference on Artificial Intelligence and Law, organized under IAAIL, includes normative multi-agent systems, computational legal argumentation, and computational negotiation. The series became annual in 2025; the link describes the announced 2027 edition.

- **[JURIX](https://jurix.nl/)**: The annual International Conference on Legal Knowledge and Information Systems covers legal AI and normative systems, including autonomous-agent reasoning, norm emergence, agent-based policy modeling, and computational negotiation. The linked foundation page describes the 2026 call.

- **[DEON](https://deonconferences.org/)**: The biennial International Conference on Deontic Logic and Normative Systems studies formal normative concepts and reasoning, including agency, argumentation, multi-agent systems, and norm revision. The society site links proceedings, teaching resources, and the announced 2027 edition.

- **[Artificial Intelligence and Law](https://link.springer.com/journal/10506/aims-and-scope)**: An adjacent legal-AI journal on formal and computational models of legal knowledge, reasoning, and decision-making. Topics include adversarial and normative reasoning, automated legal agents, and electronic legal institutions.

- **[Journées Francophones sur les Systèmes Multi-Agents (JFSMA)](https://www.college-smaa.fr/journees-francophones-sur-les-systemes-multi-agents-jfsma/)**: An annual francophone conference on multi-agent models, architectures, engineering, simulation, verification, and applications. The community page links to earlier editions and an open-access paper collection.

- **[WI-IAT](https://wi-consortium.org/WI_conf.php)**: The IEEE/WIC International Conference on Web Intelligence and Intelligent Agent Technology covers Web intelligence and autonomous agents, including multi-agent systems, distributed reasoning, mechanism design, and self-organization.

- **[ACSOS](https://acsos.github.io/)**: The IEEE International Conference on Autonomic Computing and Self-Organizing Systems covers self-adaptation, self-organization, and autonomic computing, including distributed systems and emergent collective behavior. It formed in 2020 through the merger of ICAC and SASO.

- **[Human-Agent Interaction (HAI)](https://hai-conference.net/conferences/)**: An international conference series on interaction between people and artificial agents, including robots and virtual agents. Topics include human–AI teaming, multi-agent interaction, trust, delegation, control, and social simulation.

- **[Human-Robot Interaction (HRI)](https://humanrobotinteraction.org/)**: The ACM/IEEE International Conference on Human-Robot Interaction brings together robotics, AI, human-computer interaction, and social and behavioral sciences. It publishes technical, design, theoretical, and user-study research on interaction between people and robots.

- **[IEEE RO-MAN](https://ro-man2026.org/)**: The IEEE International Conference on Robot and Human Interactive Communication covers human–robot interaction, including cooperation in human–robot teams, cooperative intelligence, communication, and safety. Its 2026 programme includes a multi-robot systems session.

- **[CoRL](https://www.corl.org/)**: The Conference on Robot Learning studies machine learning for robotics, including reinforcement learning, planning, control, and human–robot interaction.

- **[RLC](https://rl-conference.cc/)**: The Reinforcement Learning Conference covers reinforcement-learning theory and methods, including cooperative, competitive, and self-play multi-agent learning.

- **[IEEE Conference on Decision and Control (CDC)](https://www.ieeecss.org/event/65th-ieee-conference-decision-and-control)**: A systems and control conference with research on multi-agent coordination, safety, distributed optimization, and learning-based control. The announced 2026 programme includes dedicated multi-agent decision-making and coordination sessions.

- **[American Control Conference (ACC)](https://acc2026.a2c2.org/)**: The annual conference of the American Automatic Control Council covers control theory and applications. Its 2026 workshops include multi-agent dynamic games, safe control of large-scale multi-agent systems, and links between control, reinforcement learning, and generative AI.

- **[European Control Conference (ECC)](https://euca-ecc.org/ecc/)**: The European Control Association’s annual systems and control conference. Its 2026 programme includes a workshop on learning in multi-agent dynamic games under partial information, connecting control theory, reinforcement learning, and strategic decision-making.

- **[IFAC Conference on Networked Systems (NecSys)](https://necsys25.org/index.html)**: A conference on interacting dynamical systems, including multi-agent coordination, consensus and gossip, cooperative control and learning, distributed optimization, and network games. Its scope includes communication constraints and cooperation in the presence of adversaries. The link describes the 2025 edition.

- **[Learning for Dynamics and Control (L4DC)](https://sites.google.com/usc.edu/l4dc2026)**: An annual conference on learning, control, and optimization of dynamical systems, including distributed learning, multi-agent reinforcement learning, and multi-robot coordination.

- **[ICRA](https://2026.ieee-icra.org/)**: The IEEE International Conference on Robotics and Automation includes research and workshops on multi-agent robotic systems.

- **[IROS](https://www.rsj.or.jp/en/event/international/iros.html)**: The IEEE/RSJ International Conference on Intelligent Robots and Systems includes multi-robot systems, planning for multiple robots, and robotic task planning.

- **[RSS](https://roboticsconference.org/)**: Robotics: Science and Systems publishes robotics research, including multi-robot and networked systems, planning, control, and learning.

- **[IEEE MRS](https://www.sutd.edu.sg/mrs2025/)**: The IEEE International Symposium on Multi-Robot and Multi-Agent Systems covers coordination, planning, distributed algorithms, perception, and interaction in robot teams. The link describes the 2025 edition.

- **[DARS](https://kuralab.github.io/dars2026/)**: The International Symposium on Distributed Autonomous Robotic Systems covers multi-robot coordination, swarm robotics, distributed perception, and collective embodied intelligence. The series has run biennially since 1992.

- **[WAFR](https://algorithmic-robotics.org/)**: The biennial World Symposium on the Algorithmic Foundations of Robotics focuses on algorithm design, analysis, and mathematical foundations. Its scope includes multi-agent systems, distributed robotics, motion planning, game theory, and distributed algorithms. The link describes the 2026 edition.

- **[ANTS](https://ants2026.org/)**: The International Conference on Swarm Intelligence covers natural and artificial self-organizing systems, swarm optimization, swarm robotics, and distributed learning, coordination, and control in many-agent systems.

- **[SWARM](https://www27.swarm-systems.org/)**: The International Symposium on Swarm Behavior and Bio-Inspired Robotics connects biological and engineering research on collective intelligence, swarm robotics, multi-agent systems, decentralized control, and distributed systems. The link describes the announced 2027 edition.

- **[Simulation of Adaptive Behavior (SAB)](https://sab-conference.org/)**: A biennial conference since 1990 on adaptive behavior in natural animals and artificial agents, connecting AI, artificial life, robotics, and behavioral science. Its scope includes collective behavior; the 2026 programme includes swarm robotics and agent-based modeling.

- **[ALIFE](https://alife.org/conferences/)**: The Conference on Artificial Life covers self-organization, swarms, stigmergy, evolutionary robotics, and the emergence of cooperation, communication, and social organization.

- **[EVOLANG](https://evolang.org/)**: The International Conference on the Evolution of Language is an adjacent interdisciplinary venue for language origins and evolution, including mathematical, agent-based, and neural-network models of communication.

- **[AIIDE](https://aaai.org/conference/aiide-2/)**: AAAI’s conference on Artificial Intelligence and Interactive Digital Entertainment is an adjacent venue for game AI, planning, agent behavior, and interactive simulation.

- **[IEEE Conference on Games (CoG)](https://cog2026.org/cfp)**: An annual adjacent venue for game-playing AI, player and opponent modeling, and games as algorithm testbeds, with research papers and AI competitions. Its 2026 competitions include cooperative LLM agents in Codenames. The link describes the 2026 edition.

- **[Distributed Computing](https://link.springer.com/journal/446/aims-and-scope)**: An adjacent journal covering distributed algorithms, synchronization, fault tolerance, communication networks, concurrency theory, and formal specification and verification. Its scope includes mobile, sensor, and ad hoc networks.

- **[ACM PODC](https://www.podc.org/about/)**: The Symposium on Principles of Distributed Computing covers distributed algorithms and systems, including fault tolerance, synchronization, self-organization, game-theoretic approaches, distributed mechanism design, and autonomous agents and robots.

- **[DISC](https://www.disc-conference.org/wp/)**: The International Symposium on Distributed Computing covers distributed algorithms and systems, including distributed learning, fault tolerance, game-theoretic and knowledge-based approaches, mobile agents, swarm robotics, and population protocols.

- **[SIROCCO](https://cyprusconferences.org/sirocco2027/)**: The International Colloquium on Structural Information and Communication Complexity studies structural knowledge, communication, and computation in decentralized systems. Topics include mobile agents, autonomous distributed systems, epistemic models, game theory, and self-stabilization. The link describes the announced 2027 edition.

- **[OPODIS](https://opodis26.software.imdea.org/)**: The International Conference on Principles of Distributed Systems covers theory, design, implementation, and evaluation of distributed systems, including mobile agents and robots, decentralized learning, self-organization, and fault tolerance. The link describes the announced December 2026 edition.

- **[SSS](https://sss2026.conf.lip6.fr/)**: The International Symposium on Stabilization, Safety, and Security of Distributed Systems covers stabilization, fault tolerance, synchronization, and formal methods. Its scope includes mobile agents, autonomous robots, population protocols, and distributed AI and machine learning. The link describes the 2026 edition.

- **[AGNTCon + MCPCon North America](https://events.linuxfoundation.org/agntcon-mcpcon-north-america/)**: A Linux Foundation conference for agent-system developers and researchers, with sessions on MCP, interoperability, multi-agent systems, evaluation, security, and operational infrastructure. The link describes the announced April 2027 edition.

- **[ACM EC](https://ec26.sigecom.org/)**: The ACM Conference on Economics and Computation covers mechanism design, auctions, equilibrium computation, fair division, market design, and social choice.

- **[WINE](https://wine2026conf.github.io/)**: The Conference on Web and Internet Economics covers computational game theory, learning in games and markets, mechanism design, coalitions, coordination, and collective action.

- **[ADT](https://adt2026.sciencesconf.org/?lang=en)**: The International Conference on Algorithmic Decision Theory covers algorithmic decision-making, including computational social choice, game theory, matching, multi-agent systems, preference modeling, and planning under uncertainty. The link describes the 2026 edition.

- **[SAGT](https://link.springer.com/conference/sagt)**: The International Symposium on Algorithmic Game Theory covers equilibrium computation, learning in games, mechanism design, computational social choice, fair division, and cooperative game theory.

- **[TARK](https://www.cs.cas.cz/tark2027/)**: The Conference on Theoretical Aspects of Rationality and Knowledge covers epistemic logic, bounded rationality, knowledge and action, formal analysis of games, and belief revision.

- **[LOFT](https://sites.google.com/view/loft2026/about)**: The Conference on Logic and the Foundations of Game and Decision Theory studies logical approaches to individual and interactive decision-making, including epistemic game theory, multi-agent logics, belief revision, learning, and bounded rationality. The link describes the 2026 edition.

- **[LORI](https://www.golori.org/)**: The International Conference on Logic, Rationality and Interaction covers rational agency, epistemic logic, communication, games, computational social choice, and argumentation.

- **[ACM Collective Intelligence](https://ci.acm.org/)**: An interdisciplinary conference series on collective behavior and performance, including crowds, swarms, belief formation, human teamwork, and human–AI collaboration.

- **[Human Computation (journal)](https://hcjournal.org/index.php/jhc)**: An open-access journal on information-processing systems involving human participants. Its adjacent human-computation scope includes crowd aggregation, task-routing workflows, reputation, crowdsourced analysis, and hybrid machine-learning/human-computation algorithms.

- **[HCOMP](https://hcomp.acm.org/)**: The ACM Conference on Human-AI Complementarity and Alignment studies human–AI collaboration, delegation, and hybrid workflows. It builds on the earlier AAAI series on human computation and crowdsourcing.

- **[CHI](https://chi2026.acm.org/)**: The ACM Conference on Human Factors in Computing Systems is an adjacent human–computer interaction venue. Its 2026 collaborative-systems scope includes groups, teams, crowdsourcing, and the effects of AI and robotics on collaboration.

- **[Human Factors](https://journals.sagepub.com/home/hfs)**: The Journal of the Human Factors and Ergonomics Society publishes research on people, technologies, and systems. Its adjacent scope includes automation, robotics, human–computer interaction, teamwork, and human-systems integration.

- **[IEEE Transactions on Human-Machine Systems](https://www.ieeesmc.org/publications/transactions-on-human-machine-systems/)**: An adjacent journal on human systems and organizational interactions, including cognitive ergonomics, system testing and evaluation, and human information processing.

- **[CSCW](https://cscw.acm.org/2026/)**: The ACM Conference on Computer-Supported Cooperative Work and Social Computing studies technology supporting human groups, organizations, communities, and networks. It is an adjacent venue for crowdsourcing, collective intelligence, and human coordination.

- **[GROUP](https://sigchi.org/events/group-2027/)**: The ACM International Conference on Supporting Group Work studies technology-supported human collaboration, including cooperative work, collaborative learning, sociotechnical systems, and open-source software. This is an adjacent human-collaboration venue; the link describes the 2027 edition.

- **[CAV](https://i-cav.org/)**: The International Conference on Computer-Aided Verification is an adjacent formal-methods venue covering model checking, theorem proving, synthesis, and probabilistic systems, including applications to autonomous systems.

- **[TACAS](https://tacas.info/)**: The International Conference on Tools and Algorithms for the Construction and Analysis of Systems is an adjacent venue for rigorous verification tools, model checking, stochastic systems, and synthesis. Its verified 2026 programme includes concurrent stochastic-game verification and fleet coordination.

- **[GameSec](https://www.gamesec-conf.org/)**: The Conference on Game Theory and AI for Security studies strategic decision-making, adversarial reasoning, mechanism design, and learning for security and privacy.
### Workshops

- **[Cooperative AI Workshop](https://www.cooperativeai.com/events)**: The Cooperative AI Foundation’s recurring workshops at NeurIPS and other machine-learning conferences.

- **[Engineering Multi-Agent Systems (EMAS)](https://emas-workshop.github.io/)**: A workshop series on agent architectures, programming languages, platforms, and engineering methods, with editions at AAMAS since 2013.

- **[Adaptive and Learning Agents (ALA)](https://alaworkshop2026.github.io/)**: A recurring AAMAS workshop on learning and adaptation in single- and multi-agent systems, including reinforcement learning, coordination, communication, and game theory.

- **[Research on Agent Language Models (REALM)](https://realm-workshop.github.io/2026-emnlp/)**: A workshop series on language-model agents, including agent–agent collaboration, human–agent interaction, planning, evaluation, and safety. Its second edition is listed in the EMNLP 2026 program, with [published proceedings](https://aclanthology.org/volumes/2026.realm-1/).

- **[Emergent Communication (EmeCom)](https://sites.google.com/view/emecom2022)**: A workshop series on learned communication, language emergence, and interaction among artificial agents. The link describes its fifth edition, held at ICLR 2022.

- **[From Objects to Agents (WOA)](https://sites.google.com/view/woa2026)**: A recurring workshop on multi-agent theory, coordination, communication, simulation, learning, and agent engineering. Its 27th edition was held in Salerno in June 2026, with [published proceedings](https://ceur-ws.org/Vol-4307/).

- **[Human-AI Complementarity Workshop](https://www.cmu.edu/ai-sdm/research/human-ai-workshop/)**: An annual NSF AI Institute for Societal Decision Making workshop connecting machine learning, decision science, and behavioral science. Its 2026 edition addresses dynamic alignment and complementary human–AI decisions over repeated interactions; the host page links to tutorials, abstracts, and recordings.

- **[CHI 2026 Workshop on Human-Agent Collaboration](https://chi26workshop-human-agent-collaboration.hailab.io/)**: A workshop on common ground, awareness, mixed-initiative workflows, asynchronous delegation, trust calibration, and failure recovery in human–agent partnerships. The link describes the April 13, 2026 edition at CHI.

- **[LM Playschool](https://lm-playschool.github.io/)**: An EMNLP 2026 workshop on language learning through social interaction in collaborative, task-oriented, multi-turn dialogue. It provides [published proceedings](https://aclanthology.org/volumes/2026.lmplayschool-1/) and a shared task evaluating post-trained models on held-out dialogue games relative to their base models.

- **[Foundations and Architectures for the Agentic Web (FAAW)](https://faaw.univ-tours.fr/)**: A Web Conference 2026 workshop on agent discovery, identity, authorization, interoperability, workflow orchestration, and governance. The official page records its rescheduling to a virtual event on June 30, 2026.

- **[Hypermedia Multi-Agent Systems (HyperAgents)](https://ecai2025.hyperagents.org/)**: A workshop on autonomous agents that discover resources, use tools, and act through Web environments, including interaction protocols, norms, and human–agent communities. The link describes the second workshop, co-located with ECAI 2025, with [published proceedings](https://ceur-ws.org/Vol-4084/).

- **[International Workshops on Nonmonotonic Reasoning (NMR)](https://nmr.krportal.org/)**: A workshop series on nonmonotonic, defeasible, and default reasoning, including belief revision, reasoning about actions, planning, preferences, and argumentation. Usually co-located with KR, the series links past editions and proceedings. The 2026 edition has informal CEUR proceedings.

- **[Multi-Agent Learning and Its Opportunities in the Era of Generative AI](https://iclr26-mal-gai.github.io/)**: An ICLR 2026 workshop on LLM-based multi-agent systems, distributed control, generative methods for multi-agent learning, and human–AI interaction.

- **[Agents and Robots for reliable Engineered Autonomy (AREA)](https://areaworkshop.github.io/AREA2026/)**: A workshop connecting agent systems, robotics, software engineering, and formal verification, including coordination protocols, multi-robot task allocation, and runtime verification. The link describes its sixth edition, co-located with PAAMS 2026.

- **[Formal Methods for Autonomous Systems (FMAS)](https://fmasworkshop.github.io/)**: A peer-reviewed workshop series on formal specification, modeling, and verification of autonomous systems. Topics include decision-making, runtime verification, and assurance evidence. Its 2026 programme includes distributed goal satisfaction and multi-agent belief manipulation.

- **[Autonomous Robots and Multirobot Systems (ARMS)](https://arms2026.di.unimi.it/)**: A recurring AAMAS workshop connecting autonomous-agent research and robotics, including multi-robot teamwork, planning, game-theoretic coordination, coalition formation, and swarms.

- **[Agents in Traffic and Transportation (ATT)](https://sites.google.com/unimib.it/att2026/)**: A workshop on agent-based transportation modeling, simulation, and control, including fleet coordination, routing, shared mobility, and distributed decision-making. The link describes its 14th edition, held at AAMAS 2026.

- **[Coordination and Cooperation in Multi-Agent Reinforcement Learning (CoCoMARL)](https://sites.google.com/view/cocomarl2025/home)**: An RLC workshop on cooperation, coordination, communication, and learning in multi-agent systems, with confirmed editions in 2024 and 2025.

- **[Multiagent Sequential Decision Making under Uncertainty (MSDM)](https://northumbria23.github.io/MSDM23/)**: A workshop series on multiagent planning, reasoning, learning, and agent modelling under uncertainty. The link describes its eleventh edition, held at AAMAS 2023.

- **[Coordination, Organizations, Institutions, Norms and Ethics for Governance of Multi-Agent Systems (COINE)](https://coin-workshop.github.io/)**: A workshop series on governance of open multi-agent systems through social coordination, organizations, institutions, norms, and ethics.

- **[Games, Agents, and Incentives Workshop (GAIW)](https://gtep-workshops.github.io/gaiw2026/)**: A recurring AAMAS workshop connecting game theory, computational social choice, mechanism design, fair division, and agent-mediated commerce.

- **[New Frontiers in Game-Theoretic Learning (NExT-Game)](https://sites.google.com/view/nextgame-icml26)**: An ICML 2026 workshop on game-theoretic learning, mechanism design, strategic reasoning with language models, multi-agent reinforcement learning, and evaluation of strategic capabilities.

- **[Game Theory and Mechanism Design with Large Language Models](https://llm-incentives.com/)**: An EC 2026 workshop on strategic LLM interaction, algorithmic collusion, information aggregation, delegation, and mechanism design for AI agents.

- **[Online Learning and Economics (OLE)](https://sites.google.com/uniroma1.it/ole2026/)**: An EC 2026 workshop on learning in repeated auctions, markets, mechanism and contract design, no-regret learning, equilibrium convergence, and calibration.

- **[Incentive-Based AI Alignment](https://sites.google.com/view/ec26-ai-alignment-workshop/home)**: An EC 2026 workshop on economic models of AI alignment, strategic failure modes, mechanism and contract design, bargaining, and incentive-oriented evaluation.

- **[AI for Mechanism Design and Strategic Decision Making (AIMS)](https://alimama-tech.github.io/aims-2026/)**: An ICLR 2026 workshop on AI-assisted mechanism design, strategic decision-making, multi-agent learning, and evaluation in economic applications.

- **[Trust in the New Agent Societies (TRUST)](https://sites.google.com/view/trust-2025/home-page)**: A workshop on trust, reputation, deception, identity, coordination, negotiation, and privacy in agent societies. The link describes its 23rd edition, co-located with IJCAI 2025.

- **[Explainable, Trustworthy, and Responsible AI and Multi-Agent Systems (EXTRAAMAS)](https://extraamas.histlab.hevs.ch/)**: A workshop series on explainable AI, including explanations within and between agents and interdisciplinary perspectives.

- **[LAMAS&SR](https://strategic-reasoning.github.io/lamassr26/)**: A recurring workshop on logical foundations, strategic reasoning, verification, and strategy synthesis in multi-agent systems. It combines the Logical Aspects of Multi-Agent Systems and Strategic Reasoning workshop communities.

- **[M-PREF](https://events.mpref.org/MPref2025/)**: The Multidisciplinary Workshop on Advances in Preference Handling covers preference elicitation, learning, representation, aggregation, and reasoning, including applications to multi-agent systems, auctions, mechanism design, and planning. The link describes the 2025 edition.

- **[International Workshop on Computational Social Choice (COMSOC)](https://comsoc-community.org/workshops.html)**: A recurring interdisciplinary workshop on collective decision-making at the interface of computer science, AI, and economics, including voting, fair allocation, coalition formation, and opinion aggregation. Papers are reviewed; proceedings are informal.

- **[Multi-Agent-Based Simulation (MABS)](https://mabsworkshop.github.io/)**: A workshop series connecting multi-agent systems and social science through simulation methodology, empirical applications, and models of social behavior.

- **[Systems and Algorithms for Formal Argumentation (SAFA)](https://ceur-ws.org/Vol-4262/)**: A recurring COMMA workshop on implementations and algorithms for formal argumentation. The link provides proceedings of its sixth edition, held in 2026.

- **[Agentic AI Benchmarks and Applications for Enterprise Tasks (AABA4ET)](https://marscod.github.io/AABA4ET.NeurIPS.2026/)**: A workshop series on enterprise-agent evaluation, applications, safety, and multi-agent planning and orchestration. Its first edition was held at AAAI 2026, with a second scheduled at NeurIPS 2026.

- **[Agents in the Wild](https://agentwild-workshop.github.io/)**: A workshop series on agent safety, security, evaluation, and multi-agent coordination. Editions were held at ICLR and ICML in 2026, with a third scheduled at NeurIPS 2026.

- **[Who Verifies the Agents? Toward Reliable Agent Development](https://verify-agents-workshop.github.io/)**: A NeurIPS 2026 workshop on verifier robustness, environment-grounded evaluation, and heterogeneous verification signals, including multi-agent systems and human oversight.

- **[Interpreting Agent Behavior (IAB)](https://iab-agents.github.io/)**: A NeurIPS 2026 workshop on interpreting agent execution traces, human oversight, and human–agent interaction, including behavior in multi-agent systems.

- **[Agentic Software Engineering (AAAI-27)](https://agenticse-aaai.github.io/)**: A workshop connecting AI, software engineering, programming languages, formal methods, and research software engineering. Topics include multi-agent coordination, developer–agent collaboration, verification, and evaluation. The official AAAI schedule lists it for February 23, 2027, in Montréal.

- **[WMAC 2027: Measuring Collective Intelligence in Agentic Systems](https://aaai.org/conference/aaai/aaai-27/workshop-program/list/)**: A workshop on diagnostic evaluation of agent collectives, including coordination, communication efficiency, specialization, robustness, and human–AI teams. The official AAAI-27 program schedules it for February 23, 2027, in Montréal.

- **[Agentic Laboratories: Coordinating AI Scientists for Autonomous Physical Experimentation](https://siavashhkh.github.io/agentic-labs-aaai27/)**: A workshop on multi-agent research architectures, planning over shared instruments, embodied execution, verification, and human oversight in physical laboratories. Scheduled with AAAI-27 for February 23, 2027, in Montréal.

- **[Multi-Agent Path Finding (WoMAPF)](https://wo-mapf.github.io/aaai27/)**: A workshop series on collision-free multi-agent planning, task allocation, scheduling, and execution under practical constraints. Its eighth edition is scheduled with AAAI-27 for February 23, 2027, in Montréal.

- **[Who Does Your AI Agent Work For? A Workshop on Loyal Agents](https://loyalagents.github.io/aaai27/)**: An AAAI-27 workshop on user representation, authenticated delegation, counterparty interactions, evaluation, transaction standards, and governance. The official AAAI schedule assigns February 23, 2027, in Montréal; the organizer page still lists February 22 or 23.

- **[Human-Centric Agentic Mobility Services](https://agentic-mobility-workshop.github.io/)**: An AAAI-27 workshop on vehicle–infrastructure negotiation, fleet orchestration, multi-agent learning, and human interaction in transportation. The official AAAI schedule assigns February 22, 2027, in Montréal; the organizer page still lists February 22 or 23.

- **[Social Choice for AI Ethics and Safety (SC4AI)](https://sites.google.com/view/sc4ai/workshops/sc4ai27)**: A workshop series connecting social choice, AI alignment, and ethics. Topics include preference aggregation, pluralistic alignment, collective oversight, and mechanism design for human–AI and AI–AI interaction. The 2027 edition is scheduled with AAAI-27 for February 22 in Montréal.

- **[Theory of Mind for AI (ToM4AI)](https://tom4ai.github.io/)**: A multidisciplinary initiative and workshop series connecting cognitive science, AI, and multi-agent systems. Research topics include plan and goal recognition, epistemic reasoning, agent communication, human–AI interaction, and evaluation. Its third workshop is scheduled with AAAI-27 for February 23, 2027, in Montréal.
### Communities and summer schools

- **[Agentic AI Foundation (AAIF)](https://aaif.io/about)**: A Linux Foundation community hosting open protocols and software for AI agents, including MCP, Agent2Agent, goose, AGENTS.md, and agentgateway. It supports shared project governance and collaboration across the agent ecosystem.
- **[IEEE Artificial Intelligence Standards Committee (C/AISC)](https://sagroups.ieee.org/ai-sc/)**: An IEEE Computer Society committee developing standards for AI governance and practice. Its agent-related work includes [P3971 on interoperability for scientific intelligent agent systems](https://standards.ieee.org/ieee/3971/12500/), listed as an active standards-development project in December 2026.
- **[Autonomous Agents on the Web Community Group (WebAgents)](https://www.w3.org/community/webagents/)**: A W3C community group exploring architectures and engineering for Web-based multi-agent systems, including Linked Data, Semantic Web integration, and human–agent communities. Its charter emphasizes use cases, implementation experience, and exploratory reports.
- **[EURAMAS](https://euramas.github.io/)**: The European Association for Multi-Agent Systems supports the research community through conferences, summer schools, scholarships, and awards.
- **[JSSST Special Interest Group on Multi-Agent and Cooperative Computation (MACC)](https://sites.google.com/view/sig-macc/)**: A Japanese multi-agent research community founded in 1991. It co-organizes the [SMASH symposium series](https://sites.google.com/view/sig-macc/smash), whose archive includes winter and summer editions in 2026.
- **[IFIP WG 11.11 Trust Management](https://www.ifiptm.org/)**: An adjacent research community on computational trust, reputation systems, trust-management architectures, and social and legal aspects of trust in open systems.
- **[ESHIA](https://www.eshia.org/about-us/)**: The Society for Economic Science with Heterogeneous Interacting Agents brings together researchers using agent-based approaches in economics and related fields. Its scope includes theoretical and empirical studies of emergent phenomena and collective behavior in economic and social systems.
- **[European Social Simulation Association (ESSA)](https://essa.eu.org/)**: A research community supporting social simulation through conferences, summer schools, and special interest groups, including a group on language models in agent-based modelling.
- **[Computational Social Science Society of the Americas (CSSSA)](https://computationalsocialscience.org/)**: A professional society supporting computational social science, including agent-based modeling, social simulation, and networks. Activities include conferences, workshops, and recorded research webinars.
- **[International Network for Social Network Analysis (INSNA)](https://www.insna.org/about-us)**: A professional association for social-network researchers. It sponsors the Sunbelt conference and manages the SOCNET discussion forum. Its network-methods scope is relevant to communication, influence, and network formation in multi-agent systems.
- **[CoMSES Net](https://www.comses.net/)**: A community for computational modelling in the social and ecological sciences, with a library of model code, training resources, and optional code and documentation review.
- **[ACM SIGecom](https://www.sigecom.org/)**: The ACM community for economics and computation, including mechanism design, auctions, and strategic interaction. Activities include the Economics and Computation conference, seminars, and SIGecom Exchanges.
- **[Economic Science Association (ESA)](https://www.economicscience.org/about_us.php)**: A professional association for controlled experiments on economic behavior, including game theory and markets. Organizes conferences, publishes Experimental Economics and the Journal of the Economic Science Association, and supports replication and research-method development.
- **[Society for Judgment and Decision Making (SJDM)](https://sjdm.org/)**: An interdisciplinary community spanning psychology, economics, organizational research, and decision analysis. Its annual meeting includes collective judgment and human–AI interaction; the 2026 program lists consensus decisions, AI moderation of teams, and strategic advice taking.

- **[European Association for Decision Making (EADM)](https://eadm.eu/)**: An interdisciplinary human judgment and decision-making community that organizes the biennial [SPUDM conference](https://eadm.eu/spudm/), summer schools, and workshops. SPUDM includes collective judgment, team deliberation, cooperation, and strategic interaction. EADM also supports the joint EADM/SJDM journal Judgment and Decision Making.

- **[International Society of Dynamic Games (ISDG)](https://isdg-site.net/)**: A research society for dynamic interaction among multiple decision makers, connecting game theory, optimization, decision analysis, and dynamical systems. Its [symposia and workshops](https://isdg-site.net/isdg-meetings/) provide specialist meetings; the site also links publications and [tutorials](https://isdg-site.net/resources/tutorials/) on learning in games and networked players.
- **[Game Theory Society](https://gametheorysociety.org/)**: An international society supporting game theory research, teaching, and applications through world congresses, prizes, and educational resources.
- **[ACM SIGAI](https://sigai.acm.org/)**: ACM’s Special Interest Group on Artificial Intelligence supports conferences, student programs, and AI Matters. Its activities include the Autonomous Agents Research Award.
- **[IEEE RAS Technical Committee on Multi-Robot Systems](https://www.ieee-ras.org/multi-robot-systems/)**: A research community spanning multi-robot control, coordination, cooperation, estimation, perception, and interaction.
- **[IEEE SMC Technical Committee on Distributed Intelligent Systems](https://www.ieeesmc.org/technical-activities/systems-science-and-engineering/distributed-intelligent-systems/)**: A research community for collaborative multi-agent systems, including agent architectures, simulation, optimization, and human–machine collaboration.
- **[Multi-Agent Learning Seminar](https://sites.google.com/view/berkeleymarl/home)**: A cross-institution seminar on multi-agent reinforcement learning, game theory, human–AI interaction, and agent communication, with links to past presentations.
- **[Learning-Enabled Multi-Agent Systems (LEMAS) Seminar](https://sites.google.com/berkeley.edu/lemas-seminar)**: A Berkeley–Johns Hopkins seminar series on learning and incentive design in multi-agent systems. Its schedule links past talks to recordings when available.
- **[European Agent Systems Summer School (EASSS)](https://euramas.github.io/easss2026/)**: EURAMAS’s recurring school offers courses and research exchange across theoretical and practical aspects of autonomous agents and multi-agent systems. The linked 2026 edition provides a tutorial program and preparation materials.
- **[Workshop-School on Agents, Environments, and Applications (WESAAC)](https://wesaac2024.unb.br/)**: A Brazilian workshop-school with research presentations, tutorials, and short courses on autonomous agents and multi-agent systems. The link describes its 18th edition in 2024 and provides course, programme, and proceedings links.
- **[Cooperative AI Summer School](https://www.cooperativeai.com/post/cooperative-ai-summer-school-2026-event-recap)**: A Cooperative AI Foundation program for early-career researchers and professionals, combining talks, poster sessions, and practical project work. The linked 2026 recap links to recordings and describes research on cooperation, institutions, and multi-agent evaluation.

- **[Agentic AI Summit 2026](https://rdi.berkeley.edu/events/agentic-ai-summit-2026)**: Berkeley RDI and the Responsible Decentralized Intelligence Foundation hosted this event at UC Berkeley on August 1–2, 2026. The program and recording links cover agent infrastructure, evaluation, security, scientific agent teams, and multi-agent orchestration.

### Competitions and past contests

- **[RoboCup and RoboCup Symposium](https://robocup.org/symposium)**: An international robotics and AI competition community with an annual scientific symposium. Soccer, rescue, home, and industrial leagues study robot teamwork, coordination, perception, and control.
- **[ANAC (Automated Negotiating Agents Competition)](https://ii.tudelft.nl/nego/node/7)**: An international competition, held in conjunction with AAMAS or IJCAI since 2010, in which researchers develop and benchmark automated negotiation agents.
- **[Multi-Agent Programming Contest (MAPC)](https://multiagentcontest.org/)**: A competition series using coordinated-action scenarios to compare multi-agent programming languages, platforms, and tools. The official archive documents editions from 2005 through 2022.
- **[ICCMA](https://argumentationcompetition.org/)**: The International Competition on Computational Models of Argumentation compares argumentation reasoners and distributes benchmark problems. Its 2025 edition covers abstract and assumption-based argumentation.
- **[Melting Pot Contest (2023)](https://www.cooperativeai.com/contests/melting-pot-2023)**: A NeurIPS competition, run with Google DeepMind and MIT, evaluating multi-agent reinforcement learning agents on mixed-motive cooperation problems.
- **[Concordia Contest (2024)](https://www.cooperativeai.com/contests/concordia-2024)**: A NeurIPS competition challenging participants to build language-model agents that exhibit cooperative intelligence in text-based mixed-motive scenarios.

### Historical conference series

- **[KIMAS](https://apice.unibo.it/bin/view/Event/Kimas2007)**: A historical IEEE conference on integrating knowledge-intensive multi-agent systems, with topics including collaborative systems, robotics, decision support, and communication. The institutional archive describes its third edition in 2007.

- **[Computational Logic in Multi-Agent Systems (CLIMA)](https://link.springer.com/conference/clima)**: A historical workshop series on logic-based agent representation, programming, reasoning, and verification. The linked proceedings archive includes editions from 2004 through 2014.
- **[Agreement Technologies (AT)](https://www.agreement-technologies.eu/home)**: A conference series on designing, implementing, and verifying open distributed systems through agreement among computational agents. The official archive lists seven editions from 2012 through 2020.
- **[Multiagent System Technologies (MATES)](https://link.springer.com/conference/mates)**: A German conference series on agent and multi-agent theory and applications, held from 2003 through 2017. The series has ended; the link provides its proceedings archive.

- **[Argumentation in Multi-Agent Systems (ArgMAS)](https://www.mit.edu/~irahwan/argmas/)**: A historical workshop series on argumentation theories, methods, and computational models for autonomous agents and multi-agent interaction. The COMMA community archive documents editions from 2004 through 2015.

## Contributing

Contributions are welcome. Please open a pull request that:

- uses the existing `**[Name](URL)**: description` format with a neutral, factual description,
- places detailed paper entries in the matching `papers/` catalog and reserves the reading guide for core starting points,
- places each entry in the most fitting section,
- orders resources by direct relevance and established importance, with core reading before specialized work and adjacent background,
- links the official repo, homepage, or paper (arXiv/DOI), and
- keeps descriptions factual and free of marketing language.

Suggestions, corrections, and dead-link reports via issues are equally valued.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

[CC0 1.0 Universal license](LICENSE).

To the extent possible under law, contributors have waived all copyright and related or neighboring rights to this work.
