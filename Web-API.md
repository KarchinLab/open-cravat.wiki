(OpenCRAVAT 1.6.0 feature)

OpenCRAVAT GUI supports web API for submitting a job, checking the status of a job, creating a job report, and downloading a job report. Examples below are in Python, using `requests` module.

## Submitting a job
  * Method: POST
  * Location: /submit/submit
  * Consumes: Multipart/form-data
  * Produces: a JSON object, notable fields of which are as follows.
    * status['status']: 'Submitted' for successful job submission
    * id: job ID of the submitted job
  * Form data parameters:
    * annotators: list. Annotation modules
    * reports: list. Report types
    * assembly: string. Genome assembly of input
    * forcedinputformat: string. Input format
    * note: string
  * File data: "file_x" where x is a number from 0 should be used to enumerate input files. Multiple files can be submitted as one job.

Example: 
```
>>>import requests
>>>r=requests.post('http://localhost:8060/submit/submit', files={'file_0':open('input')}, json={"options": {'annotators': ['clinvar'], 'reports': ['text'], 'assembly': 'hg38', 'note': 'test run'}})
>>>r.json()
{"job_dir": "/home/user1/open-cravat/jobs/default/191014-194928", "id": "191014-194928", "run_name": "input", "assembly": "hg38", "db_path": "/home/user1/open-cravat/jobs/default/191014-194928/input.sqlite", "orig_input_fname": ["input"], "orig_input_path": ["/home/user1/open-cravat/jobs/default/191014-194928/input"], "submission_time": "2019-10-14T19:49:31.995753", "viewable": false, "note": "", "status": "Finished", "reports": [], "open_cravat_version": "1.6.0", "annotators": [], "num_input_var": 58, "num_unique_var": 55, "num_error_input": 0, "annotator_version": {}}
```

## Checking job status
   * Method: GET
   * Location: /submit/jobs/JOBID/status (replace JOBID with the "id" value obtained from the response of the submission POST request.)
   * Produces: a JSON object, notable fields of which are as follows.
     * status: string. Latest status update of the job. When the job finishes, it will be "Finished".

Example:
```
>>>r=requests.get('http://localhost:8060/submit/jobs/191014-194928/status')
>>>r.json()['status']
"Finished"
```

## Creating report files
   * Method: POST
   * Location: /submit/jobs/JOBID/reports/REPORTTYPE (replace JOBID with the "id" value obtained from the response of the submission POST request and REPORTTYPE with a report type string.)
   * Produces: string. "done" means normal return.

Example:
```
>>>r=requests.post('http://localhost:8060/submit/jobs/191014-194928/reports/vcf')
>>>r.json
'done'
```

## Checking report files available for download
   * Method: GET
   * Location: /submit/jobs/JOBID/reports
   * Produces: a JSON list with the report types the files for which are available for download

Example:
```
>>>r=requests.get('http://localhost:8060/submit/jobs/191014-194928/reports')
>>>r.json()
['vcf']
```

## Downloading report files
   * Method: GET
   * Location: /submit/jobs/JOBID/reports/REPORTTYPE (replace JOBID with the "id" value obtained from the response of the submission POST request and REPORTTYPE with a report type string.)
   * Produces: HTTP(S) response with a report file. See "Content-Type" in its headers for the type of the file and "Content-Disposition" for the filename of the file.

Example:
```
>>>r=requests.get('http://localhost:8060/submit/jobs/191014-194928/reports/vcf')
>>>r.headers
{'Content-Disposition': 'attachment; filename=input.vcf', 'Content-Type': 'text/vcard', 'Last-Modified': 'Mon, 14 Oct 2019 10:54:48 GMT', 'Content-Length': '19624', 'Accept-Ranges': 'bytes', 'Date': 'Mon, 14 Oct 2019 10:55:22 GMT', 'Server': 'Python/3.7 aiohttp/3.6.1'}
>>>r.text
'##fileformat=VCFv4.2\n##OpenCRAVATFileDate=20191014\n##INFO=<ID=CRV,Number=A,Type=String,Description="OpenCRAVAT annotation. Format: base__note|base__coding|base__hugo|base__transcript|base__so|base__achange|base__all_mappings|base__numsample|base__samples|base__tags Explanation: base__numsample=Number of samples which contain the variant.|base__samples=Samples which contain the variant.|base__tags=Variant tags from the input file.">\n#CHROM\tPOS\tID\tREF\tALT\tQUAL\tFILTER\tINFO\tFORMAT\tS1\tS2\tno-sample\n1\t155208824\t1\tC\tT\t.\t.\tCRV="chr1"|155208824|"C"|"T"||"Yes"|"MTX1"|"ENST00000368376.7"|"missense"|"P7L"|ENST00000316721.8:MTX1:A0A0C4DFQ1:missense:P7L:C20T&ENST00000368376.7:MTX1:A0A0A0MRK6:missense:P7L:C20T&ENST00000368378.7:THBS3:P49746:2kb-upstream:(na):(na)&ENST00000457183.6:THBS3:(na):2kb-upstream:(na):(na)&ENST00000541576.5:THBS3:F5H4Z8:2kb-upstream:(na):(na)&ENST00000541990.5:THBS3:Q2HIZ1:2kb-upstream:(na):(na)&ENST00000609421.1:MTX1:(na):2kb-upstream:(na):(na)|1|"S1"|"plus_SBS_MIS"\tGT\t1|1\t.|.\t.|.\n1\t155208824\t2\tC\tG\t.\t.\tCRV="chr1"|155208824|...(truncated)
```

## Getting annotation on one variant without submitting a job using OpenCRAVAT server's live annotation
   * Method: GET
   * Location: /submit/annotate
   * Parameters
     * chrom: chromosome
     * pos: position (1-based)
     * ref_base: reference base
     * alt_base: alternate base
     * annotators: comma-delimited string of annotation module names
   * Produces: a JSON object with annotation result, which is organized by annotation module names as the first level key and column names as the second level key.

Example:
```
>>> r=requests.get('http://localhost:8060/submit/annotate?chrom=chr1&pos=12777320&ref_base=G&alt_base=T&annotators=clinvar,dbsnp,exac_gene,go,rvis')
>>> r.json()
{'clinvar': {'sig': '', 'disease_refs': '', 'disease_names': '', 'rev_stat': '', 'id': ''}, 'dbsnp': {'snp': 'rs112368379'}, 'exac_gene': {'exac_pli': 3.89692512946575e-06, 'exac_prec': 0.369464079984044, 'exac_pnull': 0.630532023090827, 'exac_nontcga_pli': 2.29346103558518e-06, 'exac_nontcga_prec': 0.28488011039975, 'exac_nontcga_pnull': 0.715117596139215, 'exac_nonpsych_pli': 2.04859216406268e-06, 'exac_nonpsych_prec': 0.250289965336068, 'exac_nonpsych_pnull': 0.749707986071768, 'exac_del_score': None, 'exac_dup_score': None, 'exac_cnv_score': None, 'exac_cnv_flag': None}, 'go': {'dname': 'PRAME family member 12', 'id': 'GO:0005737;GO:0008284;GO:0043066;GO:0045596;GO:0045892', 'name': 'cytoplasm;positive regulation of cell population proliferation;negative regulation of apoptotic process;negative regulation of cell differentiation;negative regulation of transcription, DNA-templated', 'aspect': 'C;P;P;P;P', 'set_asp': 'C,P', 'go_ref': 'PMID:21873635;GO_REF:0000002;GO_REF:0000002;GO_REF:0000002;GO_REF:0000002', 'evi': 'IBA;IEA;IEA;IEA;IEA'}, 'rvis': {'rvis_evs': 1.16, 'rvis_perc_evs': 92.65, 'rvis_fdr_exac': 0.42419, 'rvis_exac': 0.94152842, 'rvis_perc_exac': 89.99457864}, 'crx': {'uid': 'noid', 'chrom': 'chr1', 'pos': 12777320, 'ref_base': 'G', 'alt_base': 'T', 'note': '', 'coding': 'Yes', 'hugo': 'PRAMEF12', 'transcript': 'ENST00000357726.4', 'so': 'synonymous', 'achange': 'A391A', 'all_mappings': '{"PRAMEF12":[["O95522","A391A","synonymous","ENST00000357726.4","G1173T"]]}'}}
```

## Accessing API with multi-user OpenCRAVAT 
The instruction above are based on OpenCRAVAT GUI run in the personal mode. If OpenCRAVAT GUI is run with --server option (multi-user mode), a session should be obtained and logged in first, as shown below. Then, replace `requests.get` and `requests.post` in the examples on this page with `session.get` and `session.post`.**
```
>>>import requests
>>>session = requests.Session()
>>>session.get('http://localhost:8060/server/login', params={'username': 'USERNAME', 'password': 'PASSWORD'})
(Then, to log out from the session)
>>>session.get('http://localhost:8060/server/logout')
```