Summary information about bridge.

File structure:

* openprocurement.integration.edr.databridge
  * \_\_init__.py -- File which call buildout when try start bridge. In this file you need only import main from main.py. **PS: Try make left it simple.**
  * bridge.py -- Main file, where you can find main function called **main**. Get config, init all workers and start bridge work.
  * journal_msg_ids -- Сonstants for bridge logging.
  * utils -- Functions which can be reused.
  * scanner -- worker which scan all tenders and filter them by `procurementMethodType`.
  * filter_tender -- worker which get scanned tenders and check if them already processed.
  * edr_handler -- get id of participants, and check them in ERD service.
  * upload_document -- upload result, from `edr_handler`, in document and attach them to participant.

