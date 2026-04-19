# Fraud-Detection-in-Transaction-Graphs-using-GNNs-and-Graph-Heuristics
This project focuses on detecting fraudulent behavior in transaction networks by
combining classical graph algorithms with Graph Neural Networks (GNNs). Transactions are modeled as a graph,
where nodes represent accounts (or transactions) and edges represent interactions or fund
transfers.
To capture structural patterns in the network, graph-based features such as degree, clustering coefficient, and PageRank are computed using classical algorithms. These features help identify suspicious behavior and are used both for heuristicbased scoring and as input to a GNN.
The GNN learns representations by leveraging both node features and graph
structure, enabling it to detect complex relational patterns that traditional methods may miss. The final system combines predictions from heuristic methods and the GNN to classify nodes as fraudulent or legitimate.
