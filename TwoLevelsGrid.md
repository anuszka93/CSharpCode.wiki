        public static void CreateTwoLevelGrid(GridControl gridC, GridView gridVMain, GridView gridVDetails, DataTable mainTable, DataTable detailsTable, string nameOfCommonColumn)
        {
            DataSet dS = new DataSet();
            dS.Tables.AddRange(new DataTable[] { mainTable, detailsTable });
            detailsTable.Columns[nameOfCommonColumn].ColumnMapping = MappingType.Hidden;
            gridC.LevelTree.Nodes.Add("Szczegóły", gridVMain);
            gridC.LevelTree.Nodes.Add("Szczegóły", gridVDetails);
            gridC.DataSource = dS.Relations.Add("Szczegóły", mainTable.Columns[nameOfCommonColumn], detailsTable.Columns[nameOfCommonColumn]).ParentTable;
            gridC.RefreshDataSource();
        }