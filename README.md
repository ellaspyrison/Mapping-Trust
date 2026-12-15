# Mapping Trust: Exploring the Bitcoin OTC Network

## Overview

How does trust develop within an online network, and what can the relationships between users tell us about the structure of that network?

For this project, I used graph theory and social network analysis to explore the Bitcoin OTC (Over-the-Counter) trust network. Using Python and NetworkX, I analyzed how users rated one another, looking at both positive and negative interactions to better understand how trust and distrust are distributed throughout the network.

One of the main things I wanted to explore was whether users who distrust one another are connected in any meaningful way, and whether community detection could reveal patterns that might not be immediately obvious when looking at individual relationships.

## Dataset

- **Source:** Stanford Network Analysis Project (SNAP) – Bitcoin OTC Trust Weighted Signed Network.
- **Network:** Online user-to-user trust ratings.
- **Users:** 5,881
- **Ratings:** 35,592
- **Positive ratings:** Approximately 89.99% of all ratings.

Each node represents a user, while the edges represent ratings between users. These ratings can be positive or negative, allowing the network to capture both trust and distrust.

## Methodology

I used Python to clean, organize, analyze, and visualize the network. My analysis focused on several areas:

1. **Network Construction:** Used Pandas and NetworkX to organize the original dataset and construct a graph representing the relationships between users.
2. **Network Structure:** Examined overall network characteristics, including density, reciprocity, and connectivity.
3. **Trust and Distrust Analysis:** Separated positive and negative interactions to explore how trust and distrust differed throughout the network.
4. **Centrality Analysis:** Examined user connectivity and influence through network measures to identify users with particularly important positions in the network.
5. **Community Detection:** Applied Louvain community detection to explore how users clustered together based on their relationships.
6. **Visualization:** Created network graphs and other visualizations to communicate patterns in the data.

## Key Findings

- **Network Structure:** The overall network contained 5,881 users and 35,592 ratings, with a density of approximately 0.00103.
- **Reciprocity:** The network had a reciprocity value of approximately 0.7923, indicating a substantial amount of mutual rating activity.
- **Community Detection:** Louvain community detection identified 45 communities in the positive-rating network, with a modularity score of approximately 0.5470.
- **Distrust Between Communities:** Negative interactions were more common between different communities than within the same community, with approximately 20.66% inter-community distrust compared to 2.33% intra-community distrust.
- **Negative-Only Users:** I identified 308 users who appeared exclusively in negative interactions, highlighting the importance of considering how separating positive and negative relationships can affect the overall network.

## Visualizations

The project includes visualizations exploring network structure, trust and distrust relationships, community detection, and highly connected users.

## Tools & Technologies

- **Python**
- **NetworkX**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **JupyterLab**
- **Graph Theory**
- **Social Network Analysis**
- **Louvain Community Detection**

## Project Challenges & Learning

One of the biggest challenges throughout this project was working with a network containing thousands of users and tens of thousands of relationships. Some visualizations became difficult to interpret because of the size and density of the data. I experimented with different approaches to make the results more readable, including sampling edges and focusing on the most connected users.

I also spent time exploring how positive and negative ratings affected the structure of the network, particularly when identifying users who appeared only in negative interactions. This helped me better understand the importance of how data is filtered and how those decisions influence the results of a network analysis.

Overall, this project gave me the opportunity to explore how graph theory can be used to analyze social relationships and identify patterns in networks that may not be immediately visible through traditional data analysis.

## Author

Ella Spyrison  
Data Science & Business Student
