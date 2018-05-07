

* <a href="#rotateScatter">rotate</a>
* <a href="#pcopenTourbillonSetup">pcopenTourbillonSetup</a>
* <a href="#pcopenFillHoles">pcopenFillHoles</a>
* <a href="#volumeSample">volumeSample</a>
* <a href="#opinputpath">opinputpath</a>
* <a href="#moduloBooleen">moduloBooleen</a>
* <a href="#opdigits">opdigits</a>
* <a href="#relbbox">relbbox</a>
* <a href="#fitRange">fitRange</a>
* <a href="#stamp">stamp</a>
* <a href="#quickIf">quickIf</a>
* <a href="#group">group</a>
* <a href="#detailAttribute">detailAttribute</a>
* <a href="#selectBydensite">selectBydensite</a>
* <a href="#pointAttributeByNearpointDist">pointAttributeByNearpointDist</a>

* <a href="#getOpinput1Attribute">getOpinput1Attribute</a>

* <a href="#rotateEachPoint">rotateEachPoint</a>

<h5><a id="rotateEachPoint"></a>rotateEachPoint</h5>

```c++
vector axis = vector(rand(@ptnum));
float angle = radians(ch('amount'));
matrix3 m = ident();
 
rotate(m, angle, axis);
@orient = quaternion(m);
```

<h5><a id="getOpinput1Attribute"></a>getOpinput1Attribute</h5>

```c++
float current = @opinput1_Cd.r;
```

<h5><a id="pointAttributeByNearpointDist"></a>pointAttributeByNearpointDist</h5>

```c++
@Cd=point(1,"Cd",nearpoint(1,@P,ch("dist")));
```

<h5><a id="selectBydensite"></a>selectBydensite</h5>

```c++
int pcOpenTemp = pcopen(0,"P",@P,ch("dist"),100);
@Cd = fit(pcnumfound(pcOpenTemp),0,100,0,1);
if (@Cd<0.1) removepoint(0,@ptnum);
```

<h5><a id="detailAttribute"></a>detailAttribute</h5>

```c++
detail("../foreach_begin2_metadata1/","iteration", 0) // in a for each get iteration attribute
```

<h5><a id="group"></a>group</h5>

```c++
if (@group_openEdge==1){
i@openEdge = 1;
}
```
<h5><a id="quickIf"></a>quickIf</h5>

```c++
// expression if rapide
if (@Frame% 5 == 0 , 1, 0) // return if @Frame == 0 then 1 else 0
```
<h5><a id="stamp"></a>stamp</h5>

```c++
//stamp syntax
stamp ("../copy",myAtt,0) // stamp ("path",stampParam,default value) 
```
<h5><a id="fitRange"></a>fitRange</h5>

```c++
fit($F,$FSTART,$FEND,0,1) // map a parameter based on the frame range
```
<h5><a id="relbbox"></a>relbbox</h5>

```c++
// remap the bbox from 0 to 1 for each dimension
vector bbox = relbbox(0,@P);
```
<h5><a id="opdigits"></a>opdigits</h5>

```c++
opdigits(".") // resturn the last number of the current node name 
// if name = mountain2 it will return 2
../path_`opdigits(".")`_$F5.bgeo.sc //dans un pathé mettre des backticks
../path_`padzero(4,opdigits("."))`_$F5.bgeo.sc // node name = blabla_47, `padzero(4,opdigits("."))` = 0047

```
<h5><a id="moduloBooleen"></a>moduloBooleen</h5>

```c++
$F%100==1 // if modulo de 100 is true 1 if false 0
floor(fit($F%100,0,100,0,1.1)) // return 1 ou 0 toute les 100 frames
```
<h5><a id="opinputpath"></a>opinputpath</h5>

```c++
//opinputpath return the input path (0,1,2,3)
centroid(opinputpath('.',0),D_X) // exemple with centroid
```
<h5><a id="volumeSample"></a>volumeSample</h5>

```c+++
if (volumeSample(1,"surface",@P))removepoint(0,@P); //supprime en fction d'un volume
```

<h5><a id="rotateScatter"></a>rotateScatter</h5>

```c++
//rotate by matrix m
float angle = radians(rand(@ptnum)*ch("angleMaxrange")); //rotation range
vector axis = chv("axis"); // axis rotation
matrix3 m = ident(); // matrix rotation
rotate(m, angle, axis); // apply rotation to the matrix
@orient = quaternion(m); // transform matrix to quaternion
```
```c++
// translate rotate scale pivot
matrix myTransform= maketransform(0,0,chv("t"),chv("r"),chv("s"),chv("p")); 
@orient = quaternion(matrix3(myTransform)); 

```

```c++
//rotate with random tree axis
float x = rand(@ptnum);
float y = rand(@ptnum+311);
float z = rand(@ptnum-801);
@orient = sample_orientation_uniform(set(x,y,z));

```
<h5><a id="pcopenTourbillonSetup"></a>pcopenTourbillonSetup</h5>

```c++
// tourbillion setup from la brume
// input 1 = scatter point each point will be the center of a tourbillon
// with a serachRad attribute 
// f@searchRad=fit01(rand(@ptnum+5),2.5,6); // set pscale of each point

int handleRadius = pcopen(1,"P",@P,1000,1); //look at the point we want info from 
float radius=pcfilter(handleRadius,"searchRad")*chf("multRadius"); //tranfert searchRad on all the point


int handleP=pcopen(1,"P",@P,radius,1); // look the nearpoints through the radius attribute

// declare variable
vector pointToPoint = normalize(pcfilter(handleP,"P")-@P)*-1; // create a vector that point to the scatter we are look for
vector globalDir = chv("globalDir");
vector up = set(0,1,0);

if(pcnumfound(handleP)!=0){
v@v=cross(pointToPoint,up)*ch("multTourbillion");
}
else{
v@v= globalDir;
}
// visualize it with displya point trail

```

<h5><a id="pcopenFillHoles"></a>pcopenFillHoles</h5>

```c++
float searchrad=ch("searchrad");
float mindist=ch("mindist");
int maxpoints=chi("maxpoints");
int fillpoints=chi("fillpts");

vector clpos;
int handle=pcopen(0,"P",@P,searchrad,maxpoints+1);
int i=0;
while(pciterate(handle))
{
    if (i==0) // the first point found should be the closest, in this case, itself. We want to skip it.
    {
        i++;
        continue;
    }
    pcimport(handle,"P",clpos);
    if (length(@P-clpos)>mindist)
    {
        vector pointstep=(clpos-@P)/(fillpoints*2+1); // this ensures there are no duplicate point
                                                     // at the cost of doubling the fill points number
        for (int t=0;t<fillpoints;t++)
            addpoint(0,@P+(pointstep*float(t+1)));
    }
}

```
