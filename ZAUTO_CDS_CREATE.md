##Table - ZAUTO_CDS_CREATE
#Name - Auto CDS create status
#Usage - store the status of the CDS created
#Fields
--------------------------------------------------
TABNAME	          Types	TABNAME16	      CHAR	16	0	0	Table name, 16 characters
VIEWNAME	        Types	VIEWNAME	      CHAR	30	0	0	Name of SAP Table View
ENTITYNAME	      Types	DDSTRUCOBJNAME	CHAR	30	0	0	DD: Name of a structured object (e.g. entity, context)
DDLNAME	          Types	DDLNAME	        CHAR	40	0	0	Name of a DDL Source
OBJSTATE	        Types	OBJSTATE	      CHAR	1	0	0	Status of the ABAP Dictionary object
EXISTS	          Types	FLAG	          CHAR	1	0	0	General Flag
CLIENT_WRITABLE	  Types	FLAG	          CHAR	1	0	0	General Flag
