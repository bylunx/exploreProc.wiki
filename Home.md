
# Introduction
Linux et Windows} étant 2 Systèmes d'exploitation différents, nous allons aborder la hiérarchie des processus sous Linux, il est important de noter que sur Linux tout est fichier, c'est pourquoi nous aurons plusieurs choix possibles qui s'offrent à nous (la recherche de fichier avec "find" ou la recherche de processus avec "ps"). Nous utiliserons le langage DOT (graph description language) pour dessiner des arborescences facilement dans un script. 
\bigskip

\section{Prise en main de DOT

Pour commencer, nous allons utiliser le langage DOT pour dessiner un exemple simple d'arborescence. Le langage est assez facile à comprendre, on crée un graphique comme une simple fonction, avec "graph" puis on définit nos liens entre les différentes bulles. 

\begin{lstlisting
 graph graphname {
     a -- b -- c;
     b -- d;
 
\end{lstlisting

Ensuite pour compiler notre code et afficher le résultat dans une image, on exécute cette commande (toto.dot correspond au fichier contenant le code, et toto.png l'image qu'on veut créer)

\begin{terminal[fontsize=\footnotesize,commandchars=\\\(\)]
(\color(red)root)@(\color(OliveGreen)r2res009f):(\color(blue)#) dot toto.dot -Tpng -ototo.png
\end{terminal

\bigskip
Voici le résultat en image, de notre graphique :


\begin{center
\includegraphics[scale=0.8]{toto.png
\end{center}


\newpage

\section{Script bash}

Cette partie concerne le script} pour définir toute l'arborescence} des processus, voici le script en entier :

\begin{lstlisting}
 #!/usr/bin/env bash
chemin="/tmp"
touch "$chemin/proc.dot"
> "$chemin/proc.dot"

echo "digraph mon_graphe {" >> "$chemin/proc.dot"

ps xao comm,pid,ppid,%mem |
while read line; do
  if ! [[ $line == *"PID"* ]]; then
    name=$(echo $line | cut -d " " -f1 | tr -d ' ')
    pid=$(echo $line | cut -d " " -f2 | tr -d ' ')
    ppid=$(echo $line | cut -d " " -f3 | tr -d ' ')
    int=$(echo $line | cut -d " " -f4 | tr -d ' ')
    taille=$(echo "scale=4; ($int+1)" | bc)

    if [ -n "$ppid" -a -n "$pid" ]; then
      echo "$pid [label=\"$name $pid\"];$ppid->$pid;$pid [height=$taille];$pid [width=$taille]; $pid [shape=\"box\"];" >> "$chemin/proc.dot"
    fi
fi
done
 echo "}" >> "$chemin/proc.dot"

dot "$chemin/proc.dot" -Tpng -o"$chemin/toto.png"

\end{lstlisting}

\subsection{Explication}

Nous allons maintenant détailler les différentes lignes du script}.\\
Voici l'entête} du script, premièrement on définit l'environnement} qu'on utilise grâce au shebang} (bash} notre cas). Ensuite, nous avons une variable} pour le chemin} où va être stocké les fichiers (txt, image, dot). \\
On créer le fichier "proc.dot}" où va être stocké tout notre graphique en DOT}, par sécurité} on vide le fichier à chaque utilisation du script} pour que le fichier ne soit pas rempli plusieurs fois.\\
On remplit aussi l'entête du fichier "proc.dot}".

\begin{lstlisting}
 #!/usr/bin/env bash
chemin="/tmp"
touch "$chemin/proc.dot"
> "$chemin/proc.dot"

 echo "digraph mon_graphe {" >> "$chemin/proc.dot"

\end{lstlisting}

\newpage

Pour lire} chaque processus, on utilise la commande "ps}" avec l'option "xao}" qui permet de formater le résultat} pour obtenir seulement les éléments} qui nous intéressent, c'est à dire :
\bigskip

\begin{itemize}
    \item La commande} : comm
    \item Le PID} (L'identifiant du processus) : pid
    \item Le PPID} (le pid parent) : 
    \item La mémoire} utilisé par le processus} : \%mem
\end{itemize}
\bigskip

Avec toutes ses options, il nous suffit de faire un pipe} "|}", et de lire ligne par ligne le résultat. Pour éviter de compter la première ligne (en-tête du résultat), il suffit de poser une condition, si le mot "PID" est compris dans la ligne, on ne la compte pas. Ensuite, chaque donnée est stocké dans une variable, les cuts permettent de sélectionner la valeur correspondante, et les "tr -d}" enlève les espaces inutiles. \\
\\
Pour finir, nous allons manipuler la taille} de la mémoire} de chaque processus}. Cependant, un problème nous empêche d'utiliser simplement la variable \%mem, pour chaque petit} processus, sa mémoire} est si petite que l'arrondit de \%mem} nous donne 0}. Or, le langage DOT} n'accepte pas 0} comme taille}, il faut donc rajouter la valeur de 1}. Puis, mem} est donné en nombre flottant} (float), il est donc difficile de manipuler cette variable, c'est pourquoi l'écriture de cette opération} arithmétique} peut paraître compliqué.
\begin{lstlisting}
ps xao comm,pid,ppid,%mem |
while read line; do
  if ! [[ $line == *"PID"* ]]; then
    name=$(echo $line | cut -d " " -f1 | tr -d ' ')
    pid=$(echo $line | cut -d " " -f2 | tr -d ' ')
    ppid=$(echo $line | cut -d " " -f3 | tr -d ' ')
    int=$(echo $line | cut -d " " -f4 | tr -d ' ')
    taille=$(echo "scale=4; ($int+1)" | bc)
\end{lstlisting}

\bigskip
Cette condition permet de vérifier si le processus actuel, n'est pas déjà} mort}, on vérifie la présence de son PID}, et son PPID}. Après cela, il nous reste la ligne la plus importante} du script, elle permet d'écrire dans le fichier DOT}, les liaisons} entre tout les processus}, chaque processus est représenté par son PID}. Le label} est l'étiquette qui sera affiché sur la bulle} (ou le carré}), c'est à dire le nom} du processus et son PID}. Ensuite on définit la liaison} entre les différents processus grâce à ce symbole "->}", height} et width} pour la taille}, puis " shape=box}" pour la forme carré}. 

\begin{lstlisting}
    if [ -n "$ppid" -a -n "$pid" ]; then
      echo "$pid [label=\"$name $pid\"];$ppid->$pid;$pid [height=$taille];$pid [width=$taille]; $pid [shape=\"box\"];" >> "$chemin/proc.dot"
\end{lstlisting}

\bigskip

On ferme} la fonction du graphique}, et on exécute notre code en DOT}.
\begin{lstlisting}
 echo "}" >> "$chemin/proc.dot"

dot "$chemin/proc.dot" -Tpng -o"$chemin/toto.png"
\end{lstlisting}

\newpage

\subsection{Résultat}

Voici un exemple des proportions} de taille des processus donné sur un poste de l'IUT}.\\
On remarque que les processus les plus gourmands en mémoire} sont ceux de firefox} (navigateur Web) et de l'affichage du bureau (Xorg}) mais aussi de l'environnement} de bureau} (cinnamon}).

\begin{center}
\includegraphics[scale=0.55]{diagramme_DOTv2.png}
\end{center}

\bigskip
\bigskip  
Le graphique entier} est beaucoup trop} grand} pour être affiché sur ce compte rendu car ses résolutions peuvent dépassées les 20 000} * 2000} en fonction de la taille} des processus}.




