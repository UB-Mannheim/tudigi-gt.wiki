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
```

Export OCR from eScriptorium.
Copy export file.

```
cd ..
mkdir ocr
cd ocr
wget https://ocr-bw.bib.uni-mannheim.de/escriptorium/media/users/73/export_doc292_fruhromantik_alto_202303101149.zip
unzip export_doc292_fruhromantik_alto_202303101149.zip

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
for i in $(ls *.xml | sort -n | sed s/_.*//); do i1=$(expr $i + 1); mv -v ${i}_*.xml $(printf %08d $i1).xml; done
)
```






