Summary information about bridge.

File structure:

* openprocurement.integration.edr.databridge
  * **\_\_init__** — file which call buildout when try start bridge. In this file you need only import main from main.py;
  * **bridge** — main file, where you can find main function called **main**. Get config, init all workers and start bridge work;
  * **journal_msg_ids** — constants for bridge logging;
  * **utils** — functions which can be reused;
  * **scanner** — worker which scan all tenders and filter them by `procurementMethodType`;
  * **filter_tender** — worker which get scanned tenders and check if them already processed;
  * **edr_handler** — get id of participants, and check them in ERD service;
  * **upload_document** — upload result, from `edr_handler`, in document and attach it to participant.

