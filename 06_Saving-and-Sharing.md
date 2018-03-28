# Saving and Sharing

## Exporting the workspace

After creating a graph, you can save the workspace by clicking on the `Menu/Save workspace`. A json file automacically will be downloaded on your machine.

## Importing the workspace
To load a workspace click on the `Menu/Load workspace`. It will load the previously loaded workspace.

## Pre-load a workspace

In order to pre-load a workspace as a start point for a demonstration:

1. Insert a data file into the `src/assets/files/` folder. The filename should end with `.data.json` by convention. For example: [shareholders.data.json](../src/assets/files/shareholders.data.json)
2. Add `?data=filename` to the url (`&data=filename` if mixing with other query strings)
3. After loading the website, it should show the graph based on the provided data file.

## Export the graph as image

To export the graph as an image, click on the `Menu/Export as SVG`. It will download a file with `odin-graph.svg` name.