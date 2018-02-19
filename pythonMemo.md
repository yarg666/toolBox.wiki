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
ball.setParms({"tx:6}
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
  
# Kwargs to access digital asset data
#callback
def onButtonPress(me,parm):

#python et digital assets
import toolutils
extra= toolutilscreateModuleFromSection('extra''ExtraPython')
def nodeId(node):


```