[README (1).md](https://github.com/user-attachments/files/35932191/README.1.md)
# Songle

Songle is a Java-based search engine that implements classical information retrieval techniques for text indexing, ranked search, spelling correction, and document clustering.

## Features

- **Ranked search:** Retrieves relevant documents using the Vector Space Model (VSM).
- **Positional indexing:** Tracks term positions within documents to support position-aware retrieval.
- **Spelling correction:** Identifies candidate corrections using Jaccard similarity and edit distance.
- **Document clustering:** Groups similar documents using K-means over the vector space index.
- **Index persistence:** Serializes and reloads index data using Java object serialization.

## Repository Structure

| Path | Description |
| --- | --- |
| `src/songle/` | Java source code |
| `lib/` | Project libraries |
| `web/` | Web application resources |
| `IndexHelper.java` | Index persistence and text-loading utilities |

## Getting Started

```bash
git clone https://github.com/carlosrochap/songle.git
cd songle
```

Open the project in a Java IDE such as IntelliJ IDEA, configure the libraries in `lib/`, and update the dataset and index paths in `IndexHelper.java` to match your local environment.
