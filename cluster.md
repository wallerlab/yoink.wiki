 # Clustering Large Complex Molecular Systems using density based partitioning

Quantum chemical calculation of large macromolecules remains challenging. Fragmentation methods provide one possible route to circumvent this problem. In the fragmentation methods, it is assumed that the different local regions of a large molecular system are only weakly influenced by the distant environment. Based on this intuition, a large system is divided into smaller fragments, which can each efficiently treated by quantum mechanical methods. The structure of the entire system can be reconstructed by recombining the individual fragments.

A density-based adaptive partitioning scheme for performing QM/MM calculations based on Voronoi partitioning can be used for clustering. The clustering algorithm is used to chunk the large molecular system into smaller parts (fragments) so as to efficiently perform sets (depends on the number of clusters formed) of QM/MM calculations using yoink.
