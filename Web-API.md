(OpenCRAVAT 1.6.0 feature)

OpenCRAVAT web server supports web API for submitting a job, checking the status of a job, creating a job report, and downloading a job report. Examples below are in Python, using `requests` module.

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
r=requests.post('http://localhost:8060/submit/submit', files={'file_0':open('input')}, json={"options": {'annotators': ['clinvar'], 'reports': ['text'], 'assembly': 'hg38', 'note': 'test run'}})
```

## Checking job status
   * Method: GET
   * Location: /submit/jobs/JOBID/status (replace JOBID with the "id" value obtained from the response of the submission POST request.)
   * Produces: a JSON object, notable fields of which are as follows.
     * status: string. Latest status update of the job. When the job finishes, it will be "Finished".

Example:
```
r=requests.get('http://localhost:8060/submit/jobs/191014-194928/status')
```

## Getting report types available for download
   * Method: GET
   * Location: /submit/jobs/JOBID/reports
   * Produces: list. Report types the files for which are available for download

Example:
```
r=requests.get('http://localhost:8060/submit/jobs/191014-194928/reports')
```

## Creating report files
   * Method: POST
   * Location: /submit/jobs/JOBID/reports/REPORTTYPE (replace JOBID with the "id" value obtained from the response of the submission POST request and REPORTTYPE with a report type string.)
   * Produces: string. "done" means normal return.

Example:
```
r=requests.post('http://localhost:8060/submit/jobs/191014-194928/reports/vcf')
```

## Downloading report files
   * Method: GET
   * Location: /submit/jobs/JOBID/reports/REPORTTYPE (replace JOBID with the "id" value obtained from the response of the submission POST request and REPORTTYPE with a report type string.)
   * Produces: HTTP(S) response with a report file. See "Content-Type" in its headers for the type of the file and "Content-Disposition" for the filename of the file.

Example:
```
r=requests.get('http://localhost:8060/submit/jobs/191014-194928/reports/vcf')
```
