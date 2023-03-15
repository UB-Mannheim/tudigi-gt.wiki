Welcome to the tudigi-gt wiki!

##  About this repository
...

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

```
# Get METS file.
wget http://tudigit.ulb.tu-darmstadt.de/mets/GK-9099-S322-1.xml
```
