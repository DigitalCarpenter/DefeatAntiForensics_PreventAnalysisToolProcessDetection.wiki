Welcome to the DefeatAntiForensics_PreventAnalysisToolProcessDetection wiki!


# What to do with RenameAnalysisTools.py:
This Script simply renames files. It also generates the md5-sum hashes and adds this hash to the end of the binary. 

## Why do we do that?
Some anti-forensics tools are checking the process list and killing processes with known analysis-tool-names like procmon.exe. Other tools are looking for hashes of known analsyis-tools. Thes script defeats those anti-forensics techniques. 
