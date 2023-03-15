Welcome to the tudigi-gt wiki!

##  About this repository

This repository contains ground truth which was created during an internship.
The selected book is from the digital collections of [ULB Darmstadt](https://www.ulb.tu-darmstadt.de/).
A copy with fulltext can be regarded  [here](https://dfg-viewer.de/show/?tx_dlf[id]=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fgt%2Ftudigi-gt%2FGK-9099-S322-1%2Fmets.xml) with the DFG viewer. The generated [ALTO files](https://ub-backup.bib.uni-mannheim.de/~stweil/gt/tudigi-gt/GK-9099-S322-1/alto/) are also available online.

##  About the work done
...

## How to use manual transcriptions and OCR results from eScriptorium for online presentation
...
Export ALTO files for GT ("manual") from eScriptorium.
Copy link export file.
Open linux shell.

```
# Create working diractory.
mkdir tudigi-gt.
cd tudigi-gt
mkdir gt
cd gt
# Get exported zip file.
wget http://ocr-bw.bib.uni-mannheim.de/escriptorium/media/users/73/export_doc292_fruhromantik_alto_202303101120.zip
# Extract files from zip file.
unzip export_doc292_fruhromantik_alto_202303101120.zip
cd ..
```

Export OCR from eScriptorium.
Copy export file.

```
mkdir ocr
cd ocr
wget https://ocr-bw.bib.uni-mannheim.de/escriptorium/media/users/73/export_doc292_fruhromantik_alto_202303101149.zip
unzip export_doc292_fruhromantik_alto_202303101149.zip
cd ..
```

Now we clean the ALTO files and collect them in a single directory.
```
# Fix access rights of all ALTO files
chmod +r */*.xml

# Remove empty lines in ALTO files.
perl -i -ne "tr|\r||d; next if /^\s*$/;print" */*.xml

# Remove GT files without GT.
rm -f $(grep -L 'CONTENT="..*"' gt/*.xml)

wget http://tudigit.ulb.tu-darmstadt.de/mets/GK-9099-S322-1.xml

# Collect GT and OCR results in a single directory.
(
# Create alto directory.
mkdir alto
# Switch to alto directory.
cd alto
# Link all OCR results.
ln -s ../ocr/*.xml .
# Overwrite links by manual transcriptions.
ln -sf ../gt/*.xml .
# Change names of ALTO links to fit the image names.
for f in $(grep -l fileIdent *.xml); do t=$(grep fileIdent $f|sed s/.*GK-9099-S322-1.//|sed s/.jpg.*/.xml/); mv -iv $f $t; done
for f in GK*.xml; do t=$(grep fileName $f|sed s/.*_//|sed s/.jpg.*/_0000.xml/); mv -iv $f $t; done
for f in $(grep -L fileIdent *.xml); do p=$(echo $f| sed s/_.*//); t=${p}_$(grep 1.${p}_.....jpg ../GK-9099-S322-1.xml|sed s/.*_//|sed s/.jpg.*/.xml/); mv -iv $f $t; done
)
```

Now add the ALTO files to the METS file. This is done with OCR-D technology.
```
# Prepare virtual environment.
python3 -m venv venv
source venv/bin/activate

#  Update pip and install ocrd.
pip install -U pip ocrd

# Clone original METS file.
ocrd workspace clone http://tudigit.ulb.tu-darmstadt.de/mets/GK-9099-S322-1.xml

# Add ALTO files to METS file.
ocrd --log-level INFO workspace bulk-add -r 'alto/(?P<pageid>[^/]+)_.*.xml' -G FULLTEXT --file-id 'filefulltext0{{ pageid }}' --page-id='phys0{{ pageid }}' --mimetype text/xml alto/*.xml

# Fix links for ALTO files in METS file.
perl -pi -e s,alto,https://ub-backup.bib.uni-mannheim.de/~stweil/gt/tudigi-gt/GK-9099-S322-1/alto, mets.xml
perl -pi -e 's/LOCTYPE="OTHER" OTHERLOCTYPE="FILE"/LOCTYPE="URL"/' mets.xml
```
