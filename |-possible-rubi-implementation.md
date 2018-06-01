### Motivation

The original Rubi implementation is in Mathematica. There is an attempt to do a Python implementation in SymPy. It uses the same approach as the original, i.e., a ruleset given in the form of pattern->expression pairs that relies on the CAS to sort it out. Consequently the CAS needs pattern matching capabilities on the level needed by Rubi. SymPy uses MatchPy, note however that MatchPy attempts to provide capabilities beyond those actually needed (e.g. Rubi uses practically no sequential variables like `x___`, and parallel matching may not be necessary for the task).

The philosophy behind using the same approach is centered on the idea that Rubi is essentially software---it is in flux, and Rubi updates need to be propagated to derived implementations, ideally as changes to the ruleset. From this perspective a ruleset-centric approach is natural. The alternative idea is that Rubi is a form of knowledge, and the knowledge can be used in different ways. Moreover, the Rubi knowledge is in different states of flux, the central algebraic rulesets like 1.1.1.* are certainly crystallized now, while work seems to happen more on the periphery and other areas.

