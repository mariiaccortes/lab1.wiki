Welcome to the lab1 wiki!

The aim is the Development of a full-body interaction videogame for children with Autism based on generative graphics and a Kinect-based tracking system. Nowadays, it seems society is moving towards a better coexistence among all, which means creating for helping. Autism is one of the main issues scientists are focused on to help them develop social and communication skills. There are doctors, phycologists and engineers working together to improve themselves. Actually, it is clear that each time more children can get to carry an independent life in the future due to the help provided since childhood. The TFG presented consists of the development of a full body interaction video game for autistic children based on a Kinect based tracking system. Keywords; Autism, interaction, communication skills and tracking system. 

Autism is a neurodevelopmental disorder characterized by lack of social skills, verbal and non verbal communication and repetitive behaviors. Childhood is the main stage of development for why professionals are specially focused on the early stages of Autism. Just for this project will participate the ones on their earliest and also needed to be able to talk fluently with a high functioning autism of 70 intellectual coefficient.  

For children it is really easy to interact with the environment just by playing, which is the aim of the project as mentioned before. It is going to require a computational project which will analyze the behavior and movements while they are playing. 

Performance of the work is divided into 4 phases. First one is just for requirements gathering. Materials which will be used are two projectors, two kinects -sensors- and a big round playground area. Projectors used are Epson ones, which seems familiar because they are always in scholar areas so it can be easy for participants to feel comfortable. The sensors are black and have cameras for capturing what happens and how, it is important to avoid children feeling observed and intimidated. Something relevant to focus on is not using a square playground to prevent children from isolating themselves at corners. The location of items are clearly visual due to the design by some digital programs made by Marc. Pictures can be seen through the paper.  

Secondly, the responsibility for that video game to function is the Unity environment. It is a particle program system for calibration of camera and projector to successfully analyze the interaction between physical and virtual space. Related with that second phase is the third one, which focuses on the communication of kinects and compatibility with Unity’s program. The OSC connection is introduced, what is the computer established to start, update and sendMessage. Each Kinect has a main computer connected with OSC connection. 

The last main issue is the integration of the graphic content and prototype. It is time to set everything in motion to see if it works. It has been a great success to carry up the project to the next step, a further long-term application. Working with people is always a good idea to improve things they lack. It also helps one to improve things they have too much of, and the other way around.

Marc Domenech López. Development of a full-body interaction videogame for children with Autism based on generative graphics and a Kinect-based tracking system. https://repositori.upf.edu/handle/10230/33071?locale-attribute=en

RJ, L. (2008). Diagnosis of autism spectrum disorders in the first 3 years of life.

London, E. (2007). The Role of the Neurobiologist in Redefining the Diagnosis of Autism. New York: Brain Pathology.

Baird G, Cass H, & Slonims V. (2003). Diagnosis of autism. BMJ.

Lord, Rutter, DiLavore, & Risi. (2001). Manual of Autism Diagnostic Observation Schedule (ADOS).

Parés, N., Masri, P., van Wolferen , G., & Creed, C. (2005). Achieving Dialogue with Children with Severe Autism in an Adaptive Multisensory Interaction: The “MEDIATE” Project. IEEE TRANSACTIONS ON VISUALIZATION AND COMPUTER GRAPHICS.

Parés, N., & Parés , R. (s.f.). Interaction-Driven Virtual Reality Application Design A Particular Case: El Ball del Fanalet . UPF Audiovisual University Institute.

Mora, J., Crowell, C., Parés , N., & Heaton , P. Lands of Fog: Helping Children with Autism in Social Interaction through a Full-Body Interactive Experience. Universitat Pompeu Fabra.

Hoberman, P., Parés , N., & Parés , R. GALERIA VIRTUAL. El Ball del Fanalet. http://www.dtic.upf.edu/~gvirtual/lghtpls/lghtpl_c.htm

EPSON EB-430 Data Sheet

Kinect Sensor components. XBOX Support: https://support.xbox.com/en-TC/xbox360/kinect/kinect-sensor-components

Meisner, J. (October de 2013). Collaboration, expertise produce enhanced sensing in Xbox One.The Official Microsoft Blog: https://blogs.technet.microsoft.com/microsoft_blog/2013/10/02/collaborationexpertise-produce-enhanced-sensing-in-xbox-one

Szymczyk, M. How Does The Kinect 2 Compare To The Kinect 1? Zugara: http://zugara.com/how-does-the-kinect-2-compare-to-the-kinect-1

Kinect System Requirements. Microsoft Developer Network: https://msdn.microsoft.com/en-us/library/dn782036.aspx?f=255&MSPPError=- 2147217396

Blake, J., Echtler, F., Kerl, C., & Xiang, L. OpenKinect - Libfreenect2. Github: https://github.com/OpenKinect/libfreenect2/

García, J. Unity OSC. GitHub: https://github.com/jorgegarcia/UnityOSC

Unity - Game Engine. https://unity3d.com/

Particle System. Unity documentation: https://docs.unity3d.com/Manual/PartSysWhatIs.html

Mesh Renderer. Unity documentation: https://docs.unity3d.com/Manual/classMeshRenderer.html

Collider. Unity documentation: https://docs.unity3d.com/Manual/CollidersOverview.html

**Author contact:** 
María Cortés Díaz 
[maria.cortes04@estudiant.upf.edu]
(mailto:maria.cortes04@estudiant.upf.edu) 
Barcelona, Spain.

**CODE**

using System.Collections;
using UnityEngine.Rendering;
public class CubeClone : MonoBehaviour {

private int cloneNumber=20;
private Vector3[] position = new Vector3[20];
Mesh mesh;
Material mat;

public GameObject obj;
private GameObject[] clone = new GameObject[20];
Matrix4x4[] matrix = new Matrix4x4[20];
ShadowCastingMode castShadows;
Matrix4x4[] matrix1 ;
ShadowCastingMode castShadows1;
public bool turnOnInstance = true;
void Start () {
for (int i = 0; i < cloneNumber; i++) {
position[i] = new Vector3(Random.Range(-
4,4), Random.Range(-2,7), Random.Range(-4, 4));
}
for (int i = 0; i < cloneNumber; i++) {
clone[i] = Instantiate (obj, position[i], Quate
rnion.identity);
}

mesh = GetComponent<MeshFilter> ().mesh;
mat = GetComponent<Renderer> ().material;
matrix = new Matrix4x4[2]{ obj.transform.localToWor
ldMatrix, this.transform.localToWorldMatrix};
castShadows = ShadowCastingMode.On;
Graphics.DrawMeshInstanced (mesh, 0, mat, matrix, m
atrix.Length, null, castShadows , true, 0, null);

for (int i = 0; i < cloneNumber; i++) {
matrix1=new Matrix4x4[2]{ clone[i].transform.lo
calToWorldMatrix, this.transform.localToWorldMatrix};
Graphics.DrawMeshInstanced (mesh, 0, mat, matri
x1, matrix.Length, null, castShadows , true, 0, null);
}

void Update () {
if (turnOnInstance) {
mesh = GetComponent<MeshFilter> ().mesh;
mat = GetComponent<Renderer> ().material;
matrix = new Matrix4x4[2]{ obj.transform.localT
oWorldMatrix, this.transform.localToWorldMatrix};
castShadows = ShadowCastingMode.On;
Graphics.DrawMeshInstanced (mesh, 0, mat, matri
x, matrix.Length, null, castShadows , true, 0, null);
    
for (int i = 0; i < cloneNumber; i++) {
matrix1=new Matrix4x4[2]{ clone[i].transfor
m.localToWorldMatrix, this.transform.localToWorldMatrix};
Graphics.DrawMeshInstanced (mesh, 0, mat, m
atrix1, matrix.Length, null, castShadows , true, 0, null);
}