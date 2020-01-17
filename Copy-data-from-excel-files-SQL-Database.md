* Import data from `BridgeCare web Inventory Table` excel file in a temporary SQL table
* Import data from `Operating Rating vs Inventory Rating Data asof` excel file  table in a temporary table
* During the import process refer to `PennDOT_Report_A` table and change the column types in the import window to match the column types in `PennDOT_Report_A` table
* Write a query to fetch data from these two table and INNER JOIN on BRKey.
* Insert the query result in `PennDOT Report A` table

* Queries: -
  * 1. To remove and create PennDOT_Report_A table:

```USE [BridgeCare_Prod_Test]
GO

/****** Object:  Table [dbo].[PennDot_Report_A]    Script Date: 10/29/2019 9:58:23 AM ******/
DROP TABLE [dbo].[PennDot_Report_A]
GO

/****** Object:  Table [dbo].[PennDot_Report_A]    Script Date: 10/29/2019 9:58:23 AM ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

SET ANSI_PADDING ON
GO

CREATE TABLE [dbo].[PennDot_Report_A](
	[BRKEY] [int] IDENTITY(1,1) NOT NULL,
	[DISTRICT] [varchar](max) NULL,
	[COUNTY] [varchar](max) NULL,
	[BRIDGE_ID] [varchar](max) NULL,
	[LOCATION] [varchar](max) NULL,
	[FEATURE_CARRIED] [varchar](max) NULL,
	[FEATURE_INTERSECTED] [varchar](max) NULL,
	[OWNER_CODE] [varchar](max) NULL,
	[LENGTH] [varchar](max) NULL,
	[DECK_AREA] [varchar](max) NULL,
	[NUMBER_SPANS] [varchar](max) NULL,
	[STRUCTURE_TYPE] [varchar](max) NULL,
	[YEAR_BUILT] [varchar](max) NULL,
	[POST_STATUS] [varchar](max) NULL,
	[SINGLE] [varchar](max) NULL,
	[COMB] [varchar](max) NULL,
	[OTHER] [varchar](max) NULL,
	[DECK] [varchar](max) NULL,
	[SUP] [varchar](max) NULL,
	[SUB] [varchar](max) NULL,
	[CULV] [varchar](max) NULL,
	[STRUCT_DEF] [varchar](max) NULL,
	[FUNC_OBSOL] [varchar](max) NULL,
	[SUFF_RATE] [varchar](max) NULL,
	[BRKEY2] [varchar](max) NULL,
	[INSPDATE] [varchar](max) NULL,
	[INSPTYPE] [varchar](max) NULL,
	[INSPSTAT] [varchar](max) NULL,
	[LEG_DIST_1] [varchar](max) NULL,
	[LEG_DIST_2] [varchar](max) NULL,
	[SEN_DIST_1] [varchar](max) NULL,
	[SEN_DIST_2] [varchar](max) NULL,
	[CONG_DIST_1] [varchar](max) NULL,
	[CONG_DIST_2] [varchar](max) NULL,
	[MPO] [varchar](max) NULL,
	[MUNI_CODE] [varchar](max) NULL,
	[SUBM_AGENCY] [varchar](max) NULL,
	[LAT] [varchar](max) NULL,
	[LONG] [varchar](max) NULL,
	[DECK_AREA2] [varchar](max) NULL,
	[BUS_PLAN_NETWORK] [varchar](max) NULL,
	[FUNC_CLASS] [varchar](max) NULL,
	[OVER_WATER] [varchar](max) NULL,
	[NHS_IND] [varchar](max) NULL,
	[HBRR_ELIG] [varchar](max) NULL,
	[NBI_RATING] [varchar](max) NULL,
	[POST_STATUS_DATE] [varchar](max) NULL,
	[DECK_WIDTH] [varchar](max) NULL,
	[YEAR_RECON] [varchar](max) NULL,
	[POST_LIMIT_WEIGHT] [varchar](max) NULL,
	[POST_LIMIT_COMB] [varchar](max) NULL,
	[POST_STATUS2] [varchar](max) NULL,
	[SPEC_RESTRICT_POST] [varchar](max) NULL,
	[WATERADEQ] [varchar](max) NULL,
	[STRRATING] [varchar](max) NULL,
	[DECKGEOM] [varchar](max) NULL,
	[UNDERCLR] [varchar](max) NULL,
	[APPRALIGN] [varchar](max) NULL,
	[ADTTOTAL] [varchar](max) NULL,
	[TRUCKPCT] [varchar](max) NULL,
	[ROUTENum] [varchar](max) NULL,
	[LANE] [varchar](max) NULL,
	[ADTYEAR] [varchar](max) NULL,
	[DEFHWY] [varchar](max) NULL,
	[SUMLANE] [varchar](max) NULL,
	[ROADWIDTH] [varchar](max) NULL,
	[AROADWIDTH] [varchar](max) NULL,
	[NBISLEN] [varchar](max) NULL,
	[PROPWORK] [varchar](max) NULL,
	[IRLOAD] [varchar](max) NULL,
	[InterState] [nvarchar](50) NULL,
	[MPO_Name] [nvarchar](50) NULL,
	[MaxSpan] [nvarchar](50) NULL,
	[SKEW] [int] NULL,
	[HISTSIGN] [varchar](max) NULL,
	[HS20_OR] [float] NULL,
	[HS20_IR] [float] NULL,
	[HS20_RATIO] [float] NULL,
	[H20_OR] [float] NULL,
	[H20_IR] [float] NULL,
	[H20_RATIO] [float] NULL,
	[ML80_OR] [float] NULL,
	[ML80_IR] [float] NULL,
	[ML80_RATIO] [float] NULL,
	[TK527_OR] [float] NULL,
	[TK527_IR] [float] NULL,
	[TK527_RATIO] [float] NULL,
	[MIN_RATIO] [float] NULL,
	[BR_Cond] [nvarchar](max) NULL,
	[DECK_DUR] [nvarchar](50) NULL,
	[SUP_DUR] [nvarchar](50) NULL,
	[SUB_DUR] [nvarchar](50) NULL,
	[CULV_DUR] [nvarchar](50) NULL,
	[PREV_DECK] [nvarchar](50) NULL,
	[PREV_SUP] [nvarchar](max) NULL,
	[PREV_SUB] [nvarchar](max) NULL,
	[PREV_CULV] [nvarchar](50) NULL,
	[PREV_DECK_DUR] [nvarchar](50) NULL,
	[PREV_SUP_DUR] [nvarchar](50) NULL,
	[PREV_SUB_DUR] [nvarchar](50) NULL,
	[PREV_CULV_DUR] [nvarchar](50) NULL,
	[P3_Bridge] [int] NULL,
	[Parallel_Struct] [int] NULL,
	[StructConfig] [nvarchar](max) NULL,
	[FamilyID] [int] NULL,
	[Old_Risk_Score] [float] NULL,
	[Risk_Score] [float] NULL,
	[VCLROVER] [float] NULL,
	[VCLRUNDER] [float] NULL,
	[SERVTYPON] [varchar](max) NULL,
	[SERVTYPUND] [nvarchar](max) NULL,
	[CUSTODIAN] [nvarchar](max) NULL,
	[DKSTRUCTYP] [nvarchar](max) NULL,
	[DKSURFTYPE] [nvarchar](max) NULL,
	[DKMEMBTYPE] [nvarchar](max) NULL,
	[DKPROTECT] [nvarchar](max) NULL,
	[MATERIALMAIN] [nvarchar](max) NULL,
	[DESIGNMAIN] [nvarchar](max) NULL,
	[MATERIALAPPR] [nvarchar](max) NULL,
	[DESIGNAPPR] [nvarchar](max) NULL,
	[TOT_LENGTH] [float] NULL,
	[Final_Extra_cols_OWNER_CODE] [int] NULL,
	[DEPT_DKSTRUCTYP] [varchar](max) NULL,
	[APPR_FC_GROUP_NUM] [nvarchar](max) NULL,
	[MAIN_FC_GROUP_NUM] [nvarchar](max) NULL,
	[CRGIS_SHPOKEY_NUM] [float] NULL,
	[MATERIAL_TYPE] [varchar](max) NULL,
	[Steel_Type] [varchar](max) NULL,
	[WS] [varchar](50) NULL,
	[PAINT_COND] [varchar](50) NULL,
	[PAINT_EXTENT] [varchar](50) NULL
 CONSTRAINT [PK_PennDot_Report_A] PRIMARY KEY CLUSTERED 
(
	[BRKEY] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]

GO

SET ANSI_PADDING OFF
GO
```

* Here the database name is `BridgeCare_Prod_Test`, change it to the correct database name.


## 2. To insert data in newly created PennDOT_Report_A table

```SET IDENTITY_INSERT PennDot_Report_A ON

insert into  PennDot_Report_A (BRKEY, DISTRICT, COUNTY, BRIDGE_ID, LOCATION, FEATURE_CARRIED, FEATURE_INTERSECTED, OWNER_CODE, LENGTH,
Deck_Area, Number_Spans, Structure_Type, YEAR_BUILT, POST_STATUS, Single, Comb, Other, [DECK]
      ,[SUP]
      ,[SUB]
      ,[CULV]
      ,[BR_Cond]
      ,[DECK_DUR]
      ,[SUP_DUR]
      ,[SUB_DUR]
      ,[CULV_DUR]
      ,[PREV_DECK]
      ,[PREV_SUP]
      ,[PREV_SUB]
      ,[PREV_CULV]
      ,[PREV_DECK_DUR]
      ,[PREV_SUP_DUR]
      ,[PREV_SUB_DUR]
      ,[PREV_CULV_DUR]
      ,[Struct_Def]
      ,[Func_Obsol]
      ,[SUFF_RATE]
      ,[BRKEY2]
      ,[INSPDATE]
      ,[INSPTYPE]
      ,[INSPSTAT]
      ,[LEG_DIST_1]
      ,[LEG_DIST_2]
      ,[SEN_DIST_1]
      ,[SEN_DIST_2]
      ,[CONG_DIST_1]
      ,[CONG_DIST_2]
      ,[MPO]
      ,[MUNI_CODE]
      ,[SUBM_AGENCY]
      ,[LAT]
      ,[LONG]
      ,[Deck_Area2]
      ,[BUS_PLAN_NETWORK]
      ,[Func_Class]
      ,[Over_Water]
      ,[NHS_IND]
      ,[HBRR_ELIG]
      ,[NBI_RATING]
      ,[POST_STATUS_DATE]
      ,[deck_width]
      ,[year_recon]
      ,[POST_LIMIT_WEIGHT]
      ,[POST_LIMIT_COMB]
      ,[POST_STATUS2]
      ,[SPEC_RESTRICT_POST]
      ,[WATERADEQ]
      ,[STRRATING]
      ,[DECKGEOM]
      ,[UNDERCLR]
      ,[APPRALIGN]
      ,[ADTTOTAL]
      ,[TRUCKPCT]
      ,[ROUTENUM]
      ,[LANE]
      ,[ADTYEAR]
      ,[DEFHWY]
      ,[SUMLANE]
      ,[ROADWIDTH]
      ,[AROADWIDTH]
      ,[NBISLEN]
      ,[PROPWORK]
      ,[IRLOAD]
      ,[Interstate]
      ,[MPO_Name]
      ,[P3_Bridge]
      ,[Parallel_Struct]
      ,[StructConfig]
      ,[FamilyID]
      ,[Old_Risk_Score]
      ,[Risk_Score]
      ,[VCLROVER]
      ,[VCLRUNDER]
      ,[SERVTYPON]
      ,[SERVTYPUND]
      ,[CUSTODIAN]
      ,[DKSTRUCTYP]
      ,[DKSURFTYPE]
      ,[DKMEMBTYPE]
      ,[DKPROTECT]
      ,[SKEW]
      ,[MATERIALMAIN]
      ,[DESIGNMAIN]
      ,[MATERIALAPPR]
      ,[DESIGNAPPR]
      ,[MAXSPAN]
      ,[TOT_LENGTH]
      ,[Final_Extra_cols_OWNER_CODE]
      ,[HISTSIGN]
      ,[DEPT_DKSTRUCTYP]
      ,[APPR_FC_GROUP_NUM]
      ,[MAIN_FC_GROUP_NUM]
      ,[CRGIS_SHPOKEY_NUM]
	  
	  ,[HS20_OR]
      ,[HS20_IR]
      ,[HS20_RATIO]
      ,[H20_OR]
      ,[H20_IR]
      ,[H20_RATIO]
      ,[ML80_OR]
      ,[ML80_IR]
      ,[ML80_RATIO]
      ,[TK527_OR]
      ,[TK527_IR]
      ,[TK527_RATIO]
      ,[MIN_RATIO]
	  ,MATERIAL_TYPE
	  ,Steel_Type
	  ,WS
	  ,PAINT_COND
	  ,PAINT_EXTENT)
select BCWeb.BRKEY, DISTRICT, COUNTY, BRIDGE_ID, LOCATION, FEATURE_CARRIED, FEATURE_INTERSECTED, OWNER_CODE, LENGTH,
Deck_Area, Number_Spans, Structure_Type, YEAR_BUILT, POST_STATUS, Single, Comb, Other, [DECK]
      ,[SUP]
      ,[SUB]
      ,[CULV]
      ,[BR_Cond]
      ,[DECK_DUR]
      ,[SUP_DUR]
      ,[SUB_DUR]
      ,[CULV_DUR]
      ,[PREV_DECK]
      ,[PREV_SUP]
      ,[PREV_SUB]
      ,[PREV_CULV]
      ,[PREV_DECK_DUR]
      ,[PREV_SUP_DUR]
      ,[PREV_SUB_DUR]
      ,[PREV_CULV_DUR]
      ,[Struct_Def]
      ,[Func_Obsol]
      ,[SUFF_RATE]
      ,[BRKEY2]
      ,[INSPDATE]
      ,[INSPTYPE]
      ,[INSPSTAT]
      ,[LEG_DIST_1]
      ,[LEG_DIST_2]
      ,[SEN_DIST_1]
      ,[SEN_DIST_2]
      ,[CONG_DIST_1]
      ,[CONG_DIST_2]
      ,[MPO]
      ,[MUNI_CODE]
      ,[SUBM_AGENCY]
      ,[LAT]
      ,[LONG]
      ,[Deck_Area2]
      ,[BUS_PLAN_NETWORK]
      ,[Func_Class]
      ,[Over_Water]
      ,[NHS_IND]
      ,[HBRR_ELIG]
      ,[NBI_RATING]
      ,[POST_STATUS_DATE]
      ,[deck_width]
      ,[year_recon]
      ,[POST_LIMIT_WEIGHT]
      ,[POST_LIMIT_COMB]
      ,[POST_STATUS2]
      ,[SPEC_RESTRICT_POST]
      ,[WATERADEQ]
      ,[STRRATING]
      ,[DECKGEOM]
      ,[UNDERCLR]
      ,[APPRALIGN]
      ,[ADTTOTAL]
      ,[TRUCKPCT]
      ,[ROUTENUM]
      ,[LANE]
      ,[ADTYEAR]
      ,[DEFHWY]
      ,[SUMLANE]
      ,[ROADWIDTH]
      ,[AROADWIDTH]
      ,[NBISLEN]
      ,[PROPWORK]
      ,[IRLOAD]
      ,[Interstate]
      ,[MPO_Name]
      ,[P3_Bridge]
      ,[Parallel_Struct]
      ,[StructConfig]
      ,[FamilyID]
      ,[Old_Risk_Score]
      ,[Risk_Score]
      ,[VCLROVER]
      ,[VCLRUNDER]
      ,[SERVTYPON]
      ,[SERVTYPUND]
      ,[CUSTODIAN]
      ,[DKSTRUCTYP]
      ,[DKSURFTYPE]
      ,[DKMEMBTYPE]
      ,[DKPROTECT]
      ,[SKEW]
      ,[MATERIALMAIN]
      ,[DESIGNMAIN]
      ,[MATERIALAPPR]
      ,[DESIGNAPPR]
      ,[MAXSPAN]
      ,[TOT_LENGTH]
      ,[Final_Extra_cols_OWNER_CODE]
      ,[HISTSIGN]
      ,[DEPT_DKSTRUCTYP]
      ,[APPR_FC_GROUP_NUM]
      ,[MAIN_FC_GROUP_NUM]
      ,[CRGIS_SHPOKEY_NUM]
	  
	  ,[HS20_OR]
      ,[HS20_IR]
      ,[HS20_RATIO]
      ,[H20_OR]
      ,[H20_IR]
      ,[H20_RATIO]
      ,[ML80_OR]
      ,[ML80_IR]
      ,[ML80_RATIO]
      ,[TK527_OR]
      ,[TK527_IR]
      ,[TK527_RATIO]
      ,[MIN_RATIO]
	  ,MATERIAL_TYPE
	  ,Steel_Type
	  ,WS
	  ,PAINT_COND
	  ,PAINT_EXTENT
	   from BridgeCare_web_Inventory_Table_01_06_20 as BCWeb
       inner JOIN Operating_Rating_Vs_Inventory_Rating_Data_asof_01_06_19 as ORI ON BCWeb.BRKEY = ORI.BRKEY

	    SET IDENTITY_INSERT PennDot_Report_A OFF

--update PennDot_Report_A set INSPDATE = Original_INSPDATE
--update PennDot_Report_A set INSPDATE = '1/1/2016' where INSPDATE not like '%2016' and INSPDATE not like '%2017' and INSPDATE not like '%2018' and INSPDATE not like '%2019'
--select CAST(DECK_AREA AS float) AS DC  from PennDot_Report_A where DECK_AREA <> '--'
--update PennDot_Report_A set culv = 'N', deck = 'N', sup = 'N', sub = 'N' where culv = '_'
```

* In the above query the temporary tables are  `BridgeCare_web_Inventory_Table_01_06_20` and `Operating_Rating_Vs_Inventory_Rating_Data_asof_01_06_19` change these names to the temp tables you have created from the excel file.
* The commented code at the bottom is to correct some data issues, if there are any.
* These queries are also available in the Azure server under "Documents/ SQL server management studio"
