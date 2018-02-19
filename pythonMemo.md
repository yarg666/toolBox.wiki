* <a href="#lesBasics">lesBasics</a>
* <a href="#createnodeToMousePos">createnodeToMousePos</a>
* <a href="#callbackScript">callbackScript</a>
* <a href="#parmTemplate">parmTemplate</a>


<h5><a id="parmTemplate"></a>parmTemplate</h5>

```python

#parmTemplate reveal code
print hou.parm("/obj/sphere/anyparm").parmTemplate().asCode()
parm_group = resSim.parmTemplateGroup()
parm_folder = hou.FolderParmTemplate("folder","resSim")
parm_folder.addParmTemplate(hou.FloatParmTemplate("flipSim","flipSim",1))
parm_folder.addParmTemplate(hou.FloatParmTemplate("pyroSim","pyroSim",1))
parm_group.append(parm_folder)
resSim.setParmTemplateGroup(parm_group)

```

<h5><a id="callbackScript"></a>callbackScript</h5>

```python

#callbackScript

comming soon 


```

<h5><a id="createnodeToMousePos"></a>createnodeToMousePos</h5>

```python

p.hou.ui.paneTabofType(hou.paneTabType.NetworkEditor)
position=p.selectPosition()
newNode=p.pwd().createNode("box")
newNode.setPosition(position)

```

<h5><a id="lesBasics"></a>lesBasics</h5>

```python

#generalCommand
hou.houdinipath()#retourne les path houdini par defaut
hou.Node()
node.name()
node.setName()
node.path()

#parentEnfant
for kid in anyNode.children(): //print children of anyNode
	print kid.name()
print anyNode.parent() //print parent node name

#create node child of the current node
box = ball.createNode(«box», «newbox»)
box.destroy()

#selection
ball.setSelected(True)

#creation et paramètres
ball= hou.node("/obj/ball")
ballTx =ball.parm("tx")
print ball.evalParm("tx")
for parm in ball.parm
	print parm.name()
ball.setParms({"tx":6})
#input et output
merge = hou.node(mypath)
for input in merge.inputs()
	print input
ball= hou.node(mypath)
red.setinput(0,hou.node(mypath)
red.copk(1,240,1)	force the node to cook
red.asCode()	#montre le code du node

#acces parameter
ty = hou.parmTuple(‘/obj/ball/ty’)
ty.name()
ty.path()
ty.eval()	#retourne le part à la frame courante
ty.evalAtFrame(216)
ry=hou.parmTuple(‘/obj/ball/ry’)
ry.deleteAllKeyframes()
ry.set(45)
ry.setExpression(‘myexp’)

#set flag and display node
ball.setDisplayFlag(False)
ball.isDisplayFlagSet(False)
ball.setDislayFlag(True)
ball.isObjectDisplayed()
node.setGenericFlag(hou.nodeFlag.DisplayComment,True)
hou.ui.displayMessage("hello")

#matrices
parent = ball.parentAndSubnetTransform()
pre = ball.preTransform()
part = ball.parmTransform()

#hou.geometry class point and primitive data
pos = point.position()

#access attributes on geometry
red = hou.node(‘path’).geometry()
for attr in red.pointAttribs():
	print attr
red.saveToFile(‘path.geo’)

point = geo.createPoint() #cree un point
point.setPosition((0,0,0))
 
poly = geo.createPolygon()
 

```