# Getting started

ODIN web application interface consists of three panest. The left one is `Navigation`, the right one is `Data`, and in the middle the `Graph` appears after running a query.

## Navigation

In the navigation pane you can add or remove multiple concepts. To start, choose a concept name (default is Concept 1), then click on the blue `+` button (and `-` removes the concept). Configure the concept elements and click on the Explore icon to create a graph out of your dataset.\
The icons in each concept are:\
**Data source**: The dataset to run query on. They are indices of elastic search.\
**Fields**: Multi-seletable fields of the selected data source.\
**Types**: Multi-selectable types of the selected data source. They are fixed values of some fields.\
:mag: **Explore**: Executes a query against elastic search and returns a graph.\
:heavy_plus_sign: **Expand**: Expands selected nodes. \
:link: **Link nodes**: Connects the nodes, if there are relations between them.\
:heavy_multiplication_x:**Delete selected item**: Deletes selected node or link. \
**Delete all**: Deletes all nodes and links.

## Data

Double-clicking on the nodes or links loads related data. You can view the loaded data by clicking on the Data pane located on the right side of the screen.\
Select data source by choosing an item from Sources, then select fields you want to see by selecting one or multi fields from the Columns option.\
Data are paged based on the value set in the Configuration file. (default is `10`)

## Graph

The center pane shows a graph after running a query. Nodes and links of the graph are selectable, you can select a node, a link,  multi nodes, or multi links by clicking on them. Selecting nodes and links is helpful to do some operations on a portion of the graph.

# A detailed walkthrough

- creating a concept
- configuring a query
- ...