-- bool if = dataTable.AsEnumerable().Any(row => row.Field<int>("ColumnName") 

-- DataTable correction = editRows.DefaultView.ToTable(true, editRows.Columns["Id"].ColumnName, editRows.Columns["Place"].ColumnName)

// true, czyli tabela bez powtórzeń

-- gridTable.DefaultView.RowFilter = "CompanyName < 'I'";

-- DataView dv = dtWholeAmount.DefaultView;
   dv.Sort = "IdArticle desc";
   DataTable sortedDT = dv.ToTable();
