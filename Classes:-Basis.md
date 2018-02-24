Basis class, refers to the [basis set of the space](https://en.wikipedia.org/wiki/Quantum_state#Basis_states_of_one-particle_systems) where the problem is solved, it's used both to define the representation potential and the solver used.

The basis definition is a central part of the code and determines future expansion.

Basis are divided in 
- [Continuous](#continuous-basis) basis.
- [Discrete](#discrete-basis) basis.

Note that basis combine. So the definition for a quantum state could be in practice a combination of bases in several different spaces. For example an electron moving in a potential, is defined by its position, spin, and eventually angular momentum.
The position can be represented either continuously, **x**, or projected in a discrete basis, e.g. harmonic oscillator. Spin and angular momenta are intrinsically discrete bases (over the group SU(2) and SO(3), for the fluent in groups), with quantum numbers *s* and *l* respectively.

It might be worth it to implement explicitly this basis combination (this would enable to represent any possible quantum state), or to leave it implicitly. E.g. in the definition of a spherical basis for electron, one automatically knows that the involved quantum numbers are: the radial coordinate **r**, and either the kinetic angular momentum *l* and the spin *s*, or the total angular momentum *j* and parity *π*. This latter provision currently the most commonly used among practitioners.

### Continuous basis
Continuous basis are 

### Discrete basis

# Change of basis