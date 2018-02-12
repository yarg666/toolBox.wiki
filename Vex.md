# Vex
<a href="#cgworkshop">CgWorkshop vex</a>

<a href="#week01">week01</a>
* <a href="#laplacianSmooth">laplacianSmooth</a>
* <a href="#phylotaxisPattern">phylotaxisPattern</a>
* <a href="#superformula">superformula</a>
* <a href="#threeDeformers">threeDeformers</a>

<a href="#week02">week02</a>
* <a href="#collideDeformer">collideDeformer</a>
* <a href="#noise">noise</a>
* <a href="#tronRing">tronRing</a>

<h5><a id="cgworkshop"></a>CgWorkshop</h5>
<h5><a id="week01"></a>week01</h5>
<h5><a id="laplacianSmooth"></a>laplacianSmooth</h5>

Dans une for loop
```c++
int voisins = neighbourcount(0,@ptnum); //retourne le nombre de pts voisins.
float facteurV = 1.0/voisins ; //declare un facteur de multiplication base sur voisins
vector sommeV= {0,0,0};//declare sommeV
float scale = ch('scale');//declare un multiplicateur

foreach (int Voisins; neighbours(0,@ptnum) ) {
   sommeV += facteurV * (point (0,"P",lVoisins)-@P);  //sommeV est la somme des vecteurs voisins mult par facteurV // foreach // chaque voisin est stocké dans lVoisins
}
@P += sommeV*scale;

int voisins = neighbourcount(0,@ptnum); //retourne le nombre de pts voisins.
float facteurV = 1.0/voisins ; //declare un facteur de multiplication base sur voisins
vector sommeV= {0,0,0};//declare sommeV
float scale = ch('scale');//declare un multiplicateur

foreach (int lVoisins; neighbours(0,@ptnum) ) {
   sommeV += facteurV * (point (0,"P",lVoisins)-@P);  //sommeV est la somme des vecteurs voisins mult par facteurV // foreach // chaque voisin est stocké dans lVoisins
}
@P += sommeV*(-scale); //taubin smooth inverse le scale une fois sur deux
```

<h5><a id="phylotaxisPattern"></a>phylotaxisPattern</h5>

Dans un wrangle en detail(only once)
```c++
//declaration
int count = chi("count"); //400
float mult= ch("mult"); // 10.0
float twoPi = ch("twoPi"); // $PI*2
vector polarToCart (float angle; float radius;){
    return set (cos(angle)*radius,0,sin(angle)*radius);
} // fonction qui permet de dessiner des cercles
float radius ;
float angle = 0;
vector pos ;
float phi= ch("phi"); //(1+sqrt(5))/2 le nbre d'or
float goldAngle= twoPi/(phi+1) ; // l'angle d'or

for (int inc=0; inc<count; inc++){
    radius = mult*pow((float (inc)/float (count)),ch('pow'));
    angle  += goldAngle;
    pos = polarToCart(angle,radius);
    addpoint(geoself(),pos); // cree des pts sur lui même
}
```

<h5><a id="superformula"></a>superformula</h5>

Dans un wrangle en detail(only once)
```c++
int count = chi("count") ;

float a = ch("a");
float b = ch("b");
float m = ch("m");
float n1 = ch("n1");
float n2 = ch("n2");
float n3 = ch("n3");

float twoPi = ch("twoPi") ;
float step = twoPi/count;
float angle = 0;

for (float inc1=0 ; inc1<1; inc1+=.1){

    for (int inc=0 ; inc<count; inc ++ ) {
        float m4 = (m * angle)/4.0;
        float termA = pow(abs((cos(m4) / a)), n2);
        float termB =  pow(abs((sin(m4) / b)), n3);
        float r = pow((termA + termB), -(1 / n1));
        addpoint (geoself(),set(cos(angle)*r,sin(angle)*r,0));
        angle += step;
    }
a += .1;        
b += .1;
}
```

<h5><a id="threeDeformers"></a>threeDeformers</h5>

1.flatten
file-newOperatorType-saveToLibrary:Embedded
```c++
sop
flatten()		//edit vec fonction
}
	if (P.y<1){	//dans un otl on ne met pas les @
	P.y=0;		
	}
}
```
2.bulge
```c++
@P += 0.2*@N
```
3.collide
vcc //compile file
```c++
float  sampleGeo = volumesample(1,"surface",@P);
vector gradient = volumegradient (1,"surface",@P);

if (sampleGeo< 0) {
@Cd = {0,1, 0};
@P+= normalize(gradient)* abs(sampleGeo);
}
```

<h5><a id="week02"></a>week02</h5>

<h5><a id="collideDeformer"></a>collideDeformer</h5>

```c++
// collider
@Cd = set(0,0,0); // init Cd
vector hitPos;
float Ui,Vi;

int hitPrim =  intersect (1, @P, -@N*3, hitPos, Ui, Vi); // retur -1 if false

if (@inter>-1){
   vector hitN = prim_normal(1,hitPrim,Ui,Vi); // get norm of hitPrim
   if (dot (hitN,@N)<0){ // compare hitN and @N
   f@deformDist = length(@P-hitPos); // calculate distance betwenn hiPpos and P
   @P= hitPos; // deform @P
   }
}
@Cd.x= @deformDist; // viz deformDist
```

```c++
// Deformation factor
if (@deformDist==0.0){

    int pcOpen = pcopen(0,"P",@P,1000,50);
    float avgDef =0; //init avgDef
    float forAvgDef;

    while  (pciterate(pcOpen)){
    pcimport (pcOpen,"deformDist",forAvgDef);
    avgDef += forAvgDef;
    }
    f@DefFactor = avgDef;
}
else {
    @DefFactor = 0;
}
@Cd.y = @DefFactor;
```
```c++
//apply Deformation
if (@deformDist > 0){
    @Cd=0;
}

@P += @N * @Cd.y*ch("scale");
```

<h5><a id="noise"></a>noise</h5>

```c++
float freq= ch('freq');// mult taille du noise en xz
vector offset = chv("offset");// decale le noise
float amp = ch("amp"); // mult global scale of the noise
float noise = 0; // declare noise
vector noiseFeed = (@P*freq)+offset; // principale noise fct
// for octave system
float contribution = 1.0; // contrib factor'll be smaller for each iteration
float rough = ch("rough"); // mult for contribution globale
float lacuna = ch("lacuna"); // noiseFct mult factor for each iteration
int octave = chi("octave");

for (int i=0; i<octave; i++ ) {
noise+=fit(noise(noiseFeed),0,1,-.5,.5)*contribution;
    contribution *= rough;
    noiseFeed*=lacuna;
}

<<<<<<< HEAD
@P.y+= noise * amp; 
```

<h5><a id="tronRing"></a>tronRing</h5>

```c++
// create a simple circle with sin and cosin

float pi = chf("pi");
float twoPi = 2*pi;
float angle = radians(ch("angle"));
float rayon = ch("rayon");
int pt0 = addpoint(0,{0,0,0});
int pt1 = addpoint(0,set(cos(angle)*rayon,0,0));
int pt2 = addpoint(0,set(0,0,sin(angle)*rayon)+set(cos(angle)*rayon,0,0));

int myPrim = addprim(0,"poly");

int vertex0 = addvertex( 0, myPrim, pt0); 
int vertex1 = addvertex( 0, myPrim, pt1); 
int vertex2 = addvertex( 0, myPrim, pt2); 
```

