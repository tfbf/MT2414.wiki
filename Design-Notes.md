Let's use this note to discuss about the PLSQL scripts

You can click in on the top-right menu and enter your name.  This will help us to identify edits.


This table is used to store the gateway language verses (In this case Malayalam).  This is  the "master table".

CREATE TABLE MAL_NEHEMIAH_SMPL
(
  V_ID               NUMBER                     NOT NULL,
  TOKEN_VERSE        VARCHAR2(4000 BYTE),
  PK_MAL_TEM_SPL_ID  NUMBER                     NOT NULL
)

V_ID - A unique no. for each verse for a an input (book or chapter) ID - First 
TOKEN_VERSE - The verse with full text from gateway language
PK_MAL_TEM_SPL_ID - Primary key (Ignore for now)

This table is used to store the tokens in gateway language and local language (Pal Kuruma). This is the "Split token table"

CREATE TABLE MAL_NEHEMIAH_SMPL_TOKEN
(
  TOKEN              VARCHAR2(4000 BYTE), -- gatway language token (individual words)
  V_ID               NUMBER                     NOT NULL, -- FK to V_ID in MAL_NEHEMIAH_SMPL 
  PAL_KURUMBA_TOKEN  VARCHAR2(4000 BYTE), -- local language token (translated)
  PK_MAL_NEH_T_ID    NUMBER                     NOT NULL -- Primary key for this table - identify where this token and corresponding verse.
)

This is the unique translated token for each token in gateway language. This is the "Capture Unique Words table"

CREATE TABLE MAL_NEHEMIAH_SMPL_UNI_TOKEN
(
  TOKEN_MALAYALAM    VARCHAR2(4000 BYTE), --  gateway language token
  TOKEN_PAL_KURUMBA  VARCHAR2(4000 BYTE) -- local language token
)

The final output. This is the "Extract translated words and export."

CREATE TABLE MAL_NEHEMIAH_SMPL_CSD_EC
(
  V_ID         NUMBER                           NOT NULL, -- Verse ID
  TOKEN_VERSE  VARCHAR2(4000 BYTE) -- Final output
)

Structure of the excel sheet
-----------------------------------------------------------------------------
V_ID    |   TOKEN_VERSE
-----------------------------------------------------------------------------

The 5th step is accomplished using the builtin feature of Oracle


Creating sane text by addng 1 space before any puctuation - This is prerequiste for now - but it can be handled programatically later

In the 7th step, a distict function is called to get unique values. this output will be exported to excel file - this file will be handed over for translation
The excel sheet wil have two column one for gateway language and another for destination language


