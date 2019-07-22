**\*\*MLUw Coding\*\***

**Natural Statistics of Infants&#39; Auditory Environment Project**

1. Open target formatted transcript file 

2. Open MLUw_template file from Path: `Elmlinger_Weiss/data/transcript_data/template/MLUw_template.xlsx`

    - Save the template file with the following naming convention and save path

      Path: `Elmlinger_Weiss/data/transcript_data/MLUw_files/`

      Name: `s#_MLUw.xlsx` (replace `s#` with the subject number)

3. Copy transcript column from the `For_MLUw` tab of formatted transcript file to new excel file

    - Name the tab &#39;raw\_data&#39;

    - Create a new tab called &#39;working&#39;

    - Paste the transcript into &#39;working&#39; again and this time remove the blank cells:

    - Remove any blank cells

4. In the second column, count the words in each cell using the excel formula below:

    `=IF(LEN(TRIM(A1))=0,0,LEN(TRIM(A1))-LEN(SUBSTITUTE(A1,&quot; &quot;,&quot;&quot;))+1)`

    formula plucked from [here](https://www.extendoffice.com/documents/excel/933-excel-count-words.html)

5. Work through the document, checking for errors within the transcript and the excel algorithm.

    - Delete everything in the `delete` category in [MLUw Manual](https://github.com/selmling/Analytics-and-Data-Exploration/wiki/MLUw-Manual) document.

    - Cut and paste any parent modeling/recasting into the third column of the MLUw excel file (parent modeling will not be counted towards MLUw)

    - Remove MLUw count formula from any corresponding (voc)\* cell.

    - If (voc)\* occur interleaved with other parents&#39; speech, delete the (voc)\*