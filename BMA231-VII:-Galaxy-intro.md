_Course: HT25 Next Generation Sequencing data analysis with clinical applications (BMA231)_
<hr>

The aim of this practical is to get you started using ``Galaxy``, an open source, web-based platform for data intensive biomedical research.

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy.png" width="60%"></p>

***
# The Data

Download ``xlaev_unknown.fasta`` from CANVAS.

>Q1. What type of sequence is it?

>Q2. How long is the sequence?


# Galaxy login

For this part, you will be using [Galaxy](https://usegalaxy.eu/). 

* Log in into your account 
* Rename your history to ``Testing galaxy``. You do this in the right ``History panel``.

   <details><summary>Click to expand</summary>
   <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_0_2024.png"><br><br>
   </details>


# Upload your data

* Click on ``Upload`` on the left menu
    
  <details><summary>Click to expand</summary>  
  <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_00_2024.png" ><br><br>
  </details>

* The ``Upload from Disk or Web to Testing galaxy`` window will open
* Click on ``Choose local file``


  <details><summary>Click to expand</summary>  
  <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_01_2024.png"><br><br>
  </details>

* Select ``xlaev_unknown.fasta`` 
* Click on ``Start``

  <details><summary>Click to expand</summary>  
  <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_02_2024.png" ><br><br>
  </details>

Wait until the data has been uploaded

<details><summary>Click to expand</summary>
<img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_03_2024.png"><br><br>
</details>

You will see that your job was added on the ``History panel`` to your right

<details><summary>Click to expand</summary>
<img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_2_2024.png"><br><br>
</details>


* Click on the ``job's name`` 

   * You will see the ``format: fasta, database: ?`` along with a preview of the file

     <details><summary>Click to expand</summary>     
     <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_3_2023.png" ><br><br>
     </details>


* Click on the ``eye icon``

   * You will see the actual sequence. This is useful to control that your data is in the correct format.

     <details><summary>Click to expand</summary>     
     <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_4_2023.png"><br><br>     
     </details>


# Annotation using BLAST

To annotate any unknown protein it is common to use BLAST, this will give us similar sequences that have been annotated (usually). In our case, we will use the ``SwissProt`` database  since we have a protein sequence:

1. Search for ``blastp`` in the ``Tools panel``
2. Click on the ``NCBI BLAST+ blastp`` tool

Set the following parameters as indicated:

   3. **Protein query sequence(s)?** --> ``X: xlaev_unknown.fasta``
   4. **Subject database/sequences** --> ``Locally installed BLAST database``
   5. **Protein BLAST database** --> ``SwissProt (22 Jan 2018)``
   6. **Type of BLAST** --> ``blastp - Traditional BLASTP to compare a protein query to a protein database``
   7. **Output format** --> ``Tabular (select which columns)``
   8. **Other identifier columns** --> ``stitle = Subject Title``
   9. Click ``Run Tool``

      <details><summary>Click to expand</summary>      
      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_5_2024.png" >
      </details>


* Click on the ``job's name`` 

>Q3. In which format are the results presented? 

* Click on the ``eye icon``


>Q4. Based on these results, what kind of sequence do you have?



# Homologues extraction

Now we will extract the sequences to make a phylogenetic comparison. To do this we need the identifiers which are in the second column. Furthermore, if we use the ``pipe`` as separator, we can directly target the Uniprot Identifier that is in the 4th position (gi|120521|sp|**<u>P17663.2</u>**|FRIHB_XENLA). Let's use this:

1. Search for ``cut`` in the ``Tools panel``
2. Click on the ``Cut columns from a table`` tool

Set the following parameters as indicated:

   3. **Cut columns** --> ``c4``
   4. **Delimited by** --> ``Pipe``
   5. **From** --> Select ``X: blastp xlaev_unknown.fasta vs 'swissprot_2018-01-22'``
   6. Click ``Run Tool``
   
      <details><summary>Click to expand</summary>      
      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_7_2024.png"><br><br>
      </details>

* Click on the ``job's name`` 

>Q5. How many identifiers do you have? 

* Click on the ``eye icon``
   * You will see the list of identifiers from the BLAST results

     <details><summary>Click to expand</summary>      
     <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_8_2023.png"><br><br>
     </details>

Some programs do not allow duplicates, so let's remove them. First we need to sort our data:

1. Search for ``sort`` in the ``Tools panel``
2. Click on the ``Sort dta in ascending or descending order`` tool

Set the following parameters as indicated:

   3. **Sort Dataset** --> ``X: cut fon data X``
   4. **on column** --> ``Column: 1``
   5. **wwith flavor** --> ``Alphabetical sort``
   6. Click ``Run Tool``
   
      <details><summary>Click to expand</summary>      
      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_8a_2024.png" ><br><br>
      </details>
  
And then remove the duplicates:

1. Search for ``unique`` in the ``Tools panel``
2. Click on the ``Unique line assuming sorted input file`` tool

Set the following parameters as indicated:

   3. **File to scan for unique values** --> ``_X_: Sort don data _X_``
   4. Click ``Run Tool``
   
      <details><summary>Click to expand</summary>      
      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_8b_2024.png" ><br><br>
      </details>


Now let's extract the sequences:
   
1. Search for ``blastdbcmd`` in the ``Tools panel``
2. Click on the ``NCBI BLAST+ blastdbcmd entry(s)`` tool

Set the following parameters as indicated:

   3. **Type of BLAST database** --> ``Protein``
   4. **Subject database/sequences** --> ``Locally installed BLAST database``
   5. **Protein BLAST database** --> ``SwissProt (22 Jan 2018)``
   6. **Type of identifier list** --> ``From file``
   7. **Sequence identifier(s)** --> ``X: Unique lines on data X``
   8. Click ``Run Tool``
   
      <details><summary>Click to expand</summary>      
      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_9_2024.png" ><br><br>
      </details>

   
Inspect the file by clicking on the ``eye icon``, you should see something like:

<img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_10_2023.png"><br><br>


# Multiple sequence alignment with MAFFT

MAFFT is a program similar to ClustalW/O. It will help us to create a multiple sequence alignment

1. Search for ``mafft`` in the ``Tools panel``
2. Click on the tool

Set the following parameters as indicated:

   3. **Sequences to align** --> ``X: Sequences from blastdbmcd 'swissprot_2018-01-22'``
   4. **Data type** --> ``Amino acids``
   5. **MAFFT flavour** --> ``auto`` 
   6. Click ``Run Tool``
   
      <details><summary>Click to expand</summary>
      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_11_2024.png"><br><br>
      </details>

* Click on the ``job's name`` 
   * Click on the ``download symbol`` 
   * Save the file

     <details><summary>Click to expand</summary>
     <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_12_2023.png"><br><br>
     </details>

* Open ``Jalview``
   * Load the file
   * Have a quick look at the alignment, it should look something like:

      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_13_2023.png"><br><br>

# Phylogenetic tree 

There are different programs to generate a phylogenetic tree, Galaxy has an algorithm based on maximum likelihood: ``FastTree``


1. Search for ``fasttree`` in the ``Tools panel``
2. Click on the tool

Set the following parameters as indicated:

   3. **Aligned sequences file (FASTA or Phylip format)** --> ``fasta``
   4. **FASTA file** --> ``X: MAFFT on data X``
   5. **Protein or nucleotide alignment** --> ``Protein``
   6. Click ``Run Tool``
   
      <details><summary>Click to expand</summary>
      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_14_2024.png"><br><br>
      </details>

* Click on the ``eye icon``
   * You will see a file format based on the Newick file format, which embed additional information about each node in the tree. This format is known as the NHX format or the New Hampshire X format.
   
      <details><summary>Click to expand</summary>
      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_15_2023.png"><br><br>
      </details>

* Click on the ``job's name``
   * Click on the ``graph icon``
   * Click on the ``Phylogenetic Tree Visualization`` 

     <details><summary>Click to expand</summary>
     <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_16_2023.png"><br><br>
     </details>

You will see the phylogenetic tree:

   <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_16_2024.png" ><br><br>

To make it easier:
   1. Click on ``<<`` **Aligned sequences file (FASTA or Phylip format)** --> ``fasta``
   2. **Tree types** --> ``Circular``

      <details><summary>Click to expand</summary>
      <img src="https://github.com/bcfgothenburg/Images/blob/master/galaxy_16a_2024.png" ><br><br>
      </details>

Look for the following sequences:

* P17663
* Q5HN41
* O65100


>Q6. Do they cluster together? Why/why not?




<!--* P17663 xenopus
* Q5HN41 bacteria
* O65100 chloroplast
<img src="https://github.com/bcfgothenburg/HT21/blob/main/galaxy_17.png" ></p>


-->

### Well done! Now you should be able to use Galaxy for future exercises!

***
### Home: [Next Generation Sequencing data analysis with clinical applications](https://github.com/BDC-training/HT25/wiki)
***


_Developed by Marcela Dávila, 2021. Updated by Marcela Dávila, 2023_
