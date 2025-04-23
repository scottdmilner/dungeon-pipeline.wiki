# Organization

Layouts in Houdini should be organized into USD Groups in the Scene Graph Tree.

To assist with this, there are the **LnD Layout** node group(green) and **LnD Layout Group** (purple) node group. Feel free to use as many groups as needed to keep things organized. 

![image](https://github.com/user-attachments/assets/acf64ec8-d388-4ed2-8502-f35898cd9df2)

Naming the bottom node of each node group will name it in the Scene Graph Tree (see how the highlighted nodes above have names that match the scene graph tree). **Please name things good** so that lighters can find them later. 


# Layout Methods

As you layout assets inside of a **LnD Layout Group**, make sure that the Destination Primitive path starts with `` `@PATH` ``. This will autofill the correct path to the group and keep it up to date as things shift around. For example:

![image](https://github.com/user-attachments/assets/e37dbc71-6230-45c6-ae74-1ff8c27382f1)

## Individual Assets

To add an individual asset(s), drag it from the Layout Asset Gallery into the viewport. This will create an Asset Reference node somewhere in the graph. Disconnect it and drop it inside an LnD Layout Group. You can then transform the asset as needed in the viewport. If you add more than one asset of the same kind in the same group, make sure to name them differently (add a number or location) or else they will overwrite each other.

![image](https://github.com/user-attachments/assets/bb0e0dbe-6ffb-492d-93dd-f3d74abece38)

## Layout Node

The Solaris Layout node is a powerful tool that lets you use various brushes to place objects into the scene. It can be used both to place objects to create the layout, and also placed *below* the merge node to place clutter-type set dressing on top of the scene. In the latter case, you can still keep things organized by using multiple Layout nodes.

I was not able to get the Instancer Primitive to automatically update, so you will need to change it to ``​`@PATH`/$OS``.

Layout node documentation can be found [here](https://www.sidefx.com/docs/houdini/nodes/lop/layout.html).

## LnD Asset Cluster

The LnD Asset Cluster node allows you to quickly construct an cluster out of asset reference nodes, then use that cluster like you would an asset. First, use Asset Reference nodes to construct your cluster and feed that into the Asset Cluster node. Make sure that **Make Instanceable** is checked on all of these Asset Reference nodes:

![image](https://github.com/user-attachments/assets/9e367af9-be81-40cc-9f06-1e9618bd7093)

Next, pass the Asset Cluster node into the second input of a new Asset Reference node. Do not mark this one as instanceable. Make sure that the Destination Primitive starts with `` `@PATH`/ ``. You can then manipulate the cluster as if it were a single asset.

![image](https://github.com/user-attachments/assets/53d0e776-a184-43d1-9288-376dff4d416a)



## Lnd Cluster Builder

The Lnd Cluster builder allows for multiple assets to be combined into one asset without removing any of the "builder" assets. It can by used by placing the Lnd Cluster builder node which will create a small node network. To add assets to this cluster plug the assets that you want to combine into the 2nd input of the graftstages node. Make sure to do any transformations and changes you need before the graftstages node. You must also name the Primitive node that is on the top left of the cluster which will become your asset name.
![ClusterBuilder](https://github.com/user-attachments/assets/99077ac1-ea20-4378-8c95-d3acab2c6a18)

## Point Instancer Node

The Point Instancer node is similar to the Layout node, but allows you to be more precise by defining specific locations instead of using brushes. To set this up, create geo, like a line or curve (with resample node) inside the instancer node with the points that you want to copy geo to. Then, plug in one or more assets into the second input to copy them to those points. If you want multiple variants of a single asset, duplicate the Asset Reference node and set the variant on the duplicate.

More documentation can be found [here](https://www.sidefx.com/docs/houdini/nodes/lop/instancer.html).

![image](https://github.com/user-attachments/assets/21e063a9-f965-460d-ab20-1e1d0c48a05f)

