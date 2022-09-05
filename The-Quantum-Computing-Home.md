# The Mathematics Behind the Quantum Bit

Quantum Computing represents a paradigm shift in our way of solving computational problems. Unlike classical computers, that store information as bits (that can be either 0 or 1), quantum computers store information as **qubits** (quantum bits), that can be 0 or 1, but also can be at any _superposition_ of these two states. Essentially, a qubit can be 0 and 1 _at the same time_. Imagine a light bulb that can be on and off at the same time, or a magnetic field that points upwards and downwards at the same time... or a cat that can be dead and alive at the same time. This is the nature of a qubit. It sounds weird and astounding, because it is in fact weird and astounding. Quantum computing explores the phenomena of Quantum Mechanics, which occur at the subatomic scale, where Nature acts in mysterious ways. In order to capture the weirdness of these phenomena, the mathematical language comes to our aid. We know that math can be weird too, and no other language could accurately describe the mind-blowing things that happen in the world of Quantum Mechanics and, consequently, Quantum Computing.

We already know that each possible state of a classical bit can be represented by a number, that can be either 0 or 1. However, if we want to represent something that can be in both states simultaneously, numbers are not enough. We need mathematical objects that can be combined in different ways, so we use **vectors** instead of numbers. The state "0" will be represented by the vector

![](https://github.com/CharlesUFSJ/quantumcomputing/blob/main/Pictures/vec0.png)

and the state "1" will be represented by the vector

![](https://github.com/CharlesUFSJ/quantumcomputing/blob/main/Pictures/vec1.png)

But why vectors? In Linear Algebra we learn that vectors _live_ in a certain _world_, called **vector space**. A vector space is a set whose elements, of course, are vectors. But it's not an ordinary set. It has some special properties. If you don't remember these properties, I strongly suggest that you pick up a Linear Algebra book and do a recap of these concepts. But if you do remember, you must also know that every vector space has a special set of vectors called a _basis_. We say that the vectors of the basis _span_ the whole vector space. It means that every vector in the space can be represented as a _linear combination_ of the basis vectors. Let's think about it for a moment, giving as an example the vector space ![](https://github.com/CharlesUFSJ/quantumcomputing/blob/main/Pictures/r2.png). Every vector in this space can be represented by 

![](https://github.com/CharlesUFSJ/quantumcomputing/blob/main/Pictures/vecr2.png)

where the coefficients x and y are real numbers. This can be written as

![](https://github.com/CharlesUFSJ/quantumcomputing/blob/main/Pictures/comb.png)

This is what we call a _linear combination_ of the vectors 

![](https://github.com/CharlesUFSJ/quantumcomputing/blob/main/Pictures/vec00.png)

and

![](https://github.com/CharlesUFSJ/quantumcomputing/blob/main/Pictures/vec11.png)

Because any vector can be expressed as such linear combination, we say that these vectors form a basis of the space. They span the whole space. The exact same thing happens with qubits. Mathematically speaking, every qubit lives in a vector space spanned by the basis vectors, so that we can represent any qubit by

![](https://github.com/CharlesUFSJ/quantumcomputing/blob/main/Pictures/qubit.png)

However, this is where things get a little tricky, because unlike the vector space given in the previous example, the coefficients of the linear combination are not real numbers. They are _complex numbers_. So, the qubit is represented by a vector that lives in a vector space (it is actually called a _Hilbert Space_, but we shall not get into so many details) over the complex numbers, represented by ![](https://github.com/CharlesUFSJ/quantumcomputing/blob/main/Pictures/c2.png). Hence, while we can actually see and even draw vectors in ![](https://github.com/CharlesUFSJ/quantumcomputing/blob/main/Pictures/r2.png), we cannot do the same with vectors in ![](https://github.com/CharlesUFSJ/quantumcomputing/blob/main/Pictures/c2.png), because each coordinate is a complex number, which is a bidimensional entity (with real and imaginary parts). Thus, the representation of a qubit is actually a four-dimensional vector (if we think of it with real coordinates) and, to the best of my knowledge, no human being is capable of seeing four-dimensional objects. But that's the beauty of mathematics. We don't need to see these objects. We can represent them and we can actually operate with them!

At this point you may be asking some questions about the coefficients of the qubit, the complex numbers ![](https://github.com/CharlesUFSJ/quantumcomputing/blob/main/Pictures/alpha.png) and ![](https://github.com/CharlesUFSJ/quantumcomputing/blob/main/Pictures/beta.png). What do they stand for? These coefficients are called _amplitudes_, and they are related to the probability of a qubit collapsing to one of the possible states. And what does it mean? We have mentioned that a qubit can be 0 and 1 at the same time. This is what we call **superposition** in Quantum Mechanics. Remember the Schrödinger's cat? However, in order to obtain real information from a qubit, we must **measure** it, and when we do it, we make it collapse. It means that the qubit will exit the superposition state and take one of the two possible values: 0 or 1, just like a classical bit. But it will collapse to 0 or 1 depending on certain _probabilities_. More specifically, it will have a probability of taking the value 0, and a probability of taking the value 1, and these probabilities depend on the respective amplitudes. Namely, the probability of a qubit collapsing to each one of the two possible states is equal to the squared modulus of each respective amplitude.

