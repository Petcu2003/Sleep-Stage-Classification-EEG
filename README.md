Autor: Petcu Stefan Ciprian
Grupa: 443D
An: IV

Descrierea proiectului

Acest proiect are ca scop clasificarea automata a starilor de somn folosind semnale EEG (electroencefalograma).
Problema este una importanta in domeniul biomedical, fiind utilizata in analiza somnului si diagnosticarea tulburarilor de somn.

Starile de somn analizate sunt:

Wake (treaz)

N1 (somn usor)

N2 (somn usor)

N3 (somn profund)

REM (Rapid Eye Movement)


 Setul de date

Proiectul se bazeaza pe setul de date Sleep-EDF, care este un standard in cercetarea somnului.

Pentru scopuri academice si demonstrative, sunt utilizate semnale EEG simulate, care permit ilustrarea intregului pipeline de procesare fara a necesita acces la fisiere medicale reale.

Caracteristici principale ale datelor:

Rata de esantionare: 100 Hz

Lungimea ferestrei: 30 secunde

Canale EEG: Fpz-Cz, Pz-Oz


 Metodologie

Proiectul urmeaza un pipeline standard utilizat in literatura de specialitate:

Incarcarea si preprocesarea semnalelor EEG

Segmentarea semnalului in ferestre de 30 de secunde

Analiza distributiei claselor

Antrenarea unui model de tip CNN 1D (Convolutional Neural Network)

Evaluarea performantelor folosind metrici standard


 Model utilizat

Pentru clasificare este utilizat un model CNN 1D, datorita avantajelor sale in procesarea semnalelor EEG.

Motivele alegerii acestui model:

extrage automat caracteristici relevante din semnal

are o complexitate moderata

este frecvent utilizat in lucrari state of the art


 Evaluare

Performanta modelului este evaluata folosind urmatoarele metrici:

Accuracy

F1-score (macro)

Precision si Recall

Confusion Matrix

Aceste metrici sunt necesare din cauza dezechilibrului dintre clasele starilor de somn.


Tehnologii utilizate

Python

TensorFlow / Keras

NumPy

Matplotlib

Scikit-learn

Google Colab
.
