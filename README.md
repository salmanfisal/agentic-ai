import pandas as pd
import numpy as np
from matplotlib import pyplot as plt

data=np.array([1,2,3,4,5,6])
data1 = np.array([20,30,40,50])

print(data1.reshape(2,2))
print(data.size)

norm = np.linalg.norm(data)
''' this is known as vector magnitude where suppose
we will take a vector then create squareroot with the vector and then we get a final magnitude of the vector |A| '''
print(norm)

def dotproduct(a,b):
    data=np.array(a)
    data1 = np.array(b)
    print(np.dot(data,data1))
    ''' where it will do internally multipy as two vectors and produce a single number (scaler) 
    ex: two vector multipy each and the get final scaler value '''
    for i in range(len(data)):
       res= data[i]*data1[i]
    return res

print(dotproduct([1,2,3,4,5,6],[20,30,40,50,60,70]))

''' geometric interpretation of dot product
here is the main question what does the two vectors say about the two vectors ?
ANS : DOT PRODUCT MEASURES DIRECTIONAL ALIGNMENT

imagine two arrows starting from the same point.the dot product tells us how strongly two vectors align with each other.

there are three important cases:

case 1: same direction Angle=0

WHERE |A|= magnitude of vector A
        |B| = magnitude of vector B

        "teta" is angle between the two vectors

    A.B = |A||B|COS(0)

    since cos(0) =1

    the dot product is positive.

CASE 2: perpindicular directions ANGEL=90
    A.B =|A||B|COS(90)

    SINCE COS(90)=0

    THE DOT PRODUCT IS ZERO.
    this is called orthogonality


CASE 3:opposite directions Angel = 180

    A.B=|A||B|COS(180)

since cos(180)= -1

the dot product is negative '''




''' COSINE SIMILARITY
cosine similarity measures how similar two vectors are based on the angle between them.

in simple words :
it tells us wheather two vectors are pointing in similar directions, regardless of their magnitudes.

let's imagine we have two vectors:

A=[1,2] B=[2,4] notice B is exactly twice as A.

both vectors point in the same direction. therefore, their cosine similarity is 1

now consider: A=[1,0] B=[0,1] these vectors are perpendicular,their cosine similarity is 0

finally: A=[1,0] B=[-1,0]

these vectors point in opposire directions,their cosine similarity is -1

Mathematical formula 

cos(teta) = A.B/|A|*|B|  (A.B is Dot product, |A||B| is magnitude of A and B teta is angle between the vectors) '''


def cosineSimilarity(a,b):

    vectorA = np.array(a)
    vectorB = np.array(b)
    dotAB = np.dot(a,b)
    magA = np.linalg.norm(a)
    magB= np.linalg.norm(b)

    res = dotAB/(magA*magB)
    print(res)

cosineSimilarity([1,2,3,4,5,6],[20,30,40,50,60,70])




''' lesson 4 VECTOR SIMILARITY IN AI APPLICATIONS

1 what is embedding ?
    an embedding is a numerical representation of data. for ex, imagine you have these sentences
        "I LOVE PROGRAMMING."
        "I ENJOY WRITING CODE."
        "I LIKE EATING PIZZA"
    a trained embedding model converts each sentence into a numerical vector.

For illustration: 

    sentence 1 "i love programming."
        A = [0.82,0.65,0.91,0.23]

    sentence 2 "i enjoy writing code."

        B= [0.80,0.63,0.89,0.25]

    sentence 3 "i like eating pizza."

        c=[0.12,0.19,0.15,0.78]

these are fictional vectors, not actual model-generated embeddings.

notice-something:
    A and B have similar numerical patterns.
    A and C have different numerical patterns

A trained embedding model can encode semantic relationships so that related sentences often have similar vector representations.
this is the foundation of semantic search.

How semantic search works

imagine you're building a product similar to NotebookLLM.

A user uploads 100 PDF documents. here is the workflow:


                semantic search architecture, this architecture is a simplified form of RAG(retrieval-Augmented Generation )


                                    pdf documents
                                (uploaded documents)
                                        |
                                        |
                                    Text chunking
                            (split documents into smaller sections)
                                        |
                                        |
                                    Embedding model
                            (Convert chunks into numerical vectors)
                                        |
                                        |
                                    Vector database
                            (Store embeddings and associated text)
                                        |
                                        |
                                    user asks a question
                            (How does machine learning work ?)
                                        |
                                        |
                                    Query embedding
                            (convert question into a vector)
                                        |
                                        |
                                    similarity search
                            (compare query vector with stores vectors)
                                        |
                                        |
                                Relevant document chunks
                            (Retrive top matching results)
                                        |
                                        |
                                LLM generators an answer
                            (user retrived context to answer the question) 
                            
                            
Let's implement a miniature semantic search system
    we will simulate embeddings manually before using a real embedding model.IMAGINE OUR DATABASE CONTAINS THREE documents

    documents =["python is used for machine learnng","javascript is used for frontend development","Deep learning is uses neural networks"]

    for now it will assign fictional embeddings:
        embeddings = np.array([
            [0.9,0.8,0.7],[0.1,0.2,0.3],[0.8,0.9,0.8]
        ])

    now imagine a user searches:
        query = np.array([0.85,0.85,0.75])

we calculate the cosine similarity between the query and each document '''
def cosineSimilarity(query,embedding):
        vectorA = np.array(query)
        vectorB = np.array(embedding)
        magA = np.linalg.norm(vectorA)
        magB = np.linalg.norm(vectorB)
        if(magA==0 or magB==0):
            raise valueError("zero vector")
        dotAB = np.dot(vectorA,vectorB)
    
        cosineSimilarity = dotAB/(magA*magB)
        return cosineSimilarity

documents =["python is used for machine learnng","javascript is used for frontend development","Deep learning is uses neural networks"]

embeddings = np.array([
    [0.9,0.8,0.7],[0.1,0.2,0.3],[0.8,0.9,0.8]
])
query = np.array([0.85,0.85,0.75])


scores=[]
for embedding in embeddings:
    score=cosineSimilarity(query,embedding)
    scores.append(score)
for doc,score in zip(documents,scores):
    print(doc,score)

print(cosineSimilarity( [0.9,0.8,0.7],[0.1,0.2,0.3]))

# this gives us a similarity score for each document.

# we can rank the documents
'''
ranked = sorted(zip(documents,scores),key=lambda x:x[1],reverse=True)
for doc,score in ranked:
    print(f"{score:.4f}-->{doc}") '''


''' the highest-scoring document is returned first.

IMPORTANT: these manually assigned vectors demonstrate the retrieval mathematics.real semantic search requires embeddings produced 
by a trained embedding model.similarly scores are not guaranteed to represent human relevance perfectly. '''




query1 = np.array([0.85,0.85,0.75])

def cosine_similarity(query,embedd):
    vectorQuery = np.array(query)
    vectorembedd = np.array(embedd)
    magQuery = np.linalg.norm(vectorQuery)
    magEmbedd = np.linalg.norm(vectorembedd)
    if magQuery ==0 or magEmbedd ==0:
        raise valueError("magnitude is zero")

    dot = np.dot(vectorQuery,vectorembedd)
    cosineSim = dot/(magQuery*magEmbedd)

    return cosineSim
similar=[]
for embedding in embeddings:
    similarity = cosine_similarity(query1,embedding)
    similar.append(similarity)
    
ranked= sorted(zip(similar,documents),key=lambda x:x[0],reverse=True)

for score,res in zip(similar,documents):
    print(f"similarity score is {score} for match is {res}")




'''
Approximate Nearest Neighbour(ANN)

most important topic in Vector DataBases,semantic search,RAG, and agentic AI.

ANN is a fundamental concept you'll encounter when building applications such as

chatgPT-like systems
retrival-augmented generations(RAG)
semantic search engines
Recommentation systemsAL-powered documents

lets understand it from the mathematical foundation to pratical python implementation.

What is Nearest Neighbor(NN)
imagine you have 1 million vectors stored in a vector database. a user searches " find documents related to how does a machine learning work ?"
your application converts this query into an embedding vector.

for example:
    Q=[0.2,0.5,0.8]

your database contains :

Document                                                  vector

Doc A                                                    [0.3,0.5,0.7]
Doc B                                                    [0.9,0.1,0.2]
Doc C                                                    [0.2,0.6,0.9]
Doc D                                                    [0.1,0.4,0.8]

WE WANT TO FIND WHICH Document  vector is closest to the query vector.


2. Exact Nearest Neighbor(ENN)

the simple approach is to calculate the distance between the query vector and every vector in the database.

for example, using Euclidean distance:
d(A,B)=sqrt(i=1 to n (A(i)-B(i))^2)

lets calculate the distance between our query and Doc A.
 Q=[0.2,0.5,0.8]
 A= [0.3.0.5.0.7]
 d(A,B)=sqrt(i=1 to n (0.2-0.3)^2 +  (0.5-0.5)^2 +  (0.8-0.7)^2 )

 =sqrt(0.01+0+0.01)
 =0.1414

 we repeat this for every document, the smallest disance means the closest vector.

 problem: what happens when we have 10 million vectors, each containing 1,536 dimensions?

 we need to perform millions of distance calculations for each query. this becomes computationally expensive.

 3.Approximate Nearest Neighbor(ANN)

 this is where ANN comes in.

instead of checking every vector, ANN algorithms intelligently search a smaller portion of the vector space
to find highly similar vectors

the important Difference:

Exact NN                                                        Approximate NN

checks every vector                                             searches selected candidates

guarantee exact nearest results                                 may return an approximae result

computationally expensive a scale                               usually much faster

100% recall for exact search                                    Recall can be tuned


ANN does not mean randomly selecting vectors.it uses indexing structures and search algorithms to efficiently navigate the vector space.


Three popular ANN algorithms:
these are particularly important for AI engineering.

1. HNSW(Hierarchical Navigabe small world):
creates multiple layers of interconnected vector nodes.search starts at a higher layer and navigates toward nearby vectors.

2. IVF(inverted File Index):
Groups vectors into clusters using techniques such as k-means. search focuses on the most relevant clusters.

3. PQ(product Quantization)
compresses vectors into smaller representations to reduce memory requirements and speed up distance calculations.


pratical python implementation:
lets uses FAISS(facebook ai similarity search),a popular library for vector similarity search

pip install faiss-cpu numpy

'''

# import numpy as np 
# import faiss

# vectors = np.array([[0.3,0.5,0.7],[0.9,0.1,0.2],[0.2,0.6,0.9],[0.1,0.4,0.8],[0.8,0.7,0.1]],dtype="float32")

# #create exact L2 indexing
# index= faiss.IndexFlatL2(3)
# #store vectors
# index.add(vectors)

# #query vector
# query=np.array([[0.2,0.5,0.8]],dtype="float32")
# #find 2 nearest vectors
# distances,indices = index.search(query,2)
# print(indices)
# print(distanes)

'''
this example uses the nearest-neighbour search, not ANN.

to use an Approximate index, we can use HNSW '''

# index= faiss.IndexHNSWFlat(3,32)
# index.add(vectors)
# distances,indices = index.search(query,2)
# print(indices)
# print(distances)

''''
Here 

3 = vector dimensions.
32= HNSW graph connectivity parameter(M)
add()= inserts vectors into the index.
search() = retrives nearest candidates

for a tiny dataset, HNSW is unnecessary, its benfits become relevant with larger datasets. '''

'''
6. HOW ANN fits into RAG
this is where the concept becomes especially important for agentic AI.

typical RAG workflow:
1, split documents into chunks.
2,convert chunks into embedding vectors.
3, store embeddings in a vector database.
4,convert the user's question into an embedding.
5, use ANN to retrive relevant vectors.
6, retrive their original text.
7, pass the text to an LLM.
8, generate the final answer

ANN makes step 5 efficient.


important terminology

term                                                                meaning

Embedding                                                       numerical representation of data

vector                                                          array of numerical values

similarity                                                      how closely two vectors match    

distance geometric                                              Mathematical measurement of vector distance

index                                                           structure that accelerates searching

Recall@K                                                        how many true top-k neighbors were retrived

Latency                                                         Time taken to complete a search

HNSW                                                            Graph-based ANN algorithm

FAISS                                                           Library for efficient vector search '''

