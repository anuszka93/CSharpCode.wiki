class MySource
    {

        SqlDataAdapter dataAdapter;
        public string DatabaseConnection { get; }

        public MySource()
        {
            DatabaseConnection = GetConnectionString(MyConnectionStrings.DatabaseConnectionDev);         
            dataAdapter = new SqlDataAdapter();
            // DatabaseConnectionDev = "Data Source=serwer;User ID=userName;Password=pass;Persist Security Info=False;Initial Catalog=database"; 
        }

        public enum MyConnectionStrings
        {
            DatabaseConnectionDev,
            DatabaseConnectionProd
     
        }

        // "Provider = Microsoft.ACE.OLEDB.12.0; Data Source = " + file + "; Persist Security Info = False;";

        private static Dictionary<MyConnectionStrings, string> dictionaryOfConnectionStrings = new Dictionary<MyConnectionStrings, string>
        {
                { MyConnectionStrings.DatabaseConnectionDev, "Data Source=server; User ID = userName; Password=pass;Persist Security Info=False;Initial Catalog = database" }

        };

        public static string GetConnectionString(MyConnectionStrings typeOfString)
        {
            return dictionaryOfConnectionStrings[typeOfString];
        }

        public DataTable ExecuteProcedure(string procedure, List<SqlParameter> parameters)
        {
            using (SqlConnection connection = new SqlConnection(new MySource().DatabaseConnection))
            {
                try
                {
                    dataAdapter.InsertCommand = new SqlCommand(procedure) { CommandType = CommandType.StoredProcedure };
                    dataAdapter.InsertCommand.Connection = connection;
                    dataAdapter.InsertCommand.Parameters.AddRange(parameters.ToArray());
                    
                    DataTable T = new DataTable();
                    SqlDataAdapter myDataAdapter = new SqlDataAdapter(dataAdapter.InsertCommand);

                    myDataAdapter.SelectCommand.CommandTimeout = 12000;
                    connection.Open();
                    myDataAdapter.Fill(T);
                    return T;
                }


                catch (SqlException e)
                {
                    ErrorSource.ReportErrorsEvents("MySource", "ExecuteProcedure", e.Message);
                    DevExpress.XtraEditors.XtraMessageBox.Show(ErrorSource.GetMessage(ErrorSource.MyEnum.PermissionIssue), "Baza danych", MessageBoxButtons.OK, MessageBoxIcon.Error);
                    return null;
                }
                catch (System.StackOverflowException ex)
                {
                    ErrorSource.ReportErrorsEvents("MySource", "ExecuteProcedure", ex.Message);
                    DevExpress.XtraEditors.XtraMessageBox.Show(ErrorSource.GetMessage(ErrorSource.MyEnum.DatabaseError), "Baza danych", MessageBoxButtons.OK, MessageBoxIcon.Error);
                    return null;
                }
                finally
                {
                    connection.Close();
                }
            }

        }

        public DataTable ExecuteProcedureWithoutParameters(string procedure)
        {
            using (SqlConnection connection = new SqlConnection(new MySource().DatabaseConnection))
            {
                //try
                //{                   
                        dataAdapter.InsertCommand = new SqlCommand(procedure) { CommandType = CommandType.StoredProcedure };
                        dataAdapter.InsertCommand.Connection = connection;
                        //dataAdapter.InsertCommand.Parameters.AddRange(parameters.ToArray());
                    
                    DataTable T = new DataTable();
                    SqlDataAdapter myDataAdapter = new SqlDataAdapter(dataAdapter.InsertCommand);

                    myDataAdapter.SelectCommand.CommandTimeout = 12000;
                    connection.Open();
                    myDataAdapter.Fill(T);
                    return T;

                //}
                //catch (SqlException e)
                //{
                //    ErrorSource.ReportErrorsEvents("MySource", "ExecuteProcedure", e.Message);
                //    DevExpress.XtraEditors.XtraMessageBox.Show(ErrorSource.GetMessage(ErrorSource.MyEnum.PermissionIssue), "Baza danych", MessageBoxButtons.OK, MessageBoxIcon.Error);
                //    return null;
                //}
                //finally
                //{
                //    connection.Close();
                //}
            }
        }

        internal string ShowSaveFileDialog(string filter)
        {
            SaveFileDialog dlg = new SaveFileDialog();
            string name = Application.ProductName;
            int n = name.LastIndexOf(".") + 1;
            // if (n > 0) name = name.Substring(n, name.Length - n);
            dlg.Title = "Eksport - raport";
            // dlg.FileName = name;
            dlg.Filter = filter;
            if (dlg.ShowDialog() == DialogResult.OK) return dlg.FileName;
            return "";
        }


        //public DataTable LoadXlsIntoDataBase(string plik, string queryxls)

        //{
        //    OleDbConnection conn = new OleDbConnection();
        //    string connstring;
        //    OleDbCommand cmd;
        //    OleDbDataAdapter da;
        //    DataTable tab = new DataTable();

        //    string TypPliku = Path.GetExtension(plik);

        //    try
        //    {
        //        if (((TypPliku.Trim() == ".xlsx" == true) || (TypPliku.Trim() == ".xls" == true)) & Environment.Is64BitProcess == false)
        //        {
        //            //  connstring = "Provider=Microsoft.Jet.OLEDB.4.0;Data Source=" + plik + "; Jet OLEDB:Engine Type=5;Extended Properties=\"Excel 8.0;HDR=Yes'IMEX=2\"";
        //            connstring = "Provider=Microsoft.Jet.OLEDB.4.0;Data Source=" + plik + ";Extended Properties=\"Excel 8.0 ;HDR=Yes'IMEX=2\"";
        //            //connstring = "Provider=Microsoft.ACE.OLEDB.12.0;Data Source=" + plik + "; Extended Properties=\"Excel 12.0;HDR=Yes;IMEX=2\"";
        //            //connstring = "Provider=Microsoft.ACE.OLEDB.12.0;Data Source={0};Extended Properties='Excel 12.0;IMEX=2;HDR={1};";
        //            conn = new OleDbConnection(connstring);
        //        }
        //        else if ((TypPliku.Trim() == ".xlsx" == true) || (TypPliku.Trim() == ".xls" == true))
        //        {
        //            connstring = "Provider=Microsoft.ACE.OLEDB.12.0;Data Source=" + plik + "; Extended Properties=\"Excel 12.0;HDR=Yes;IMEX=1\"";
        //            // connstring = String.Format("Provider=Microsoft.ACE.OLEDB.12.0;Data Source={0};Extended Properties=\"Excel 12.0\"", plik);
        //            conn = new OleDbConnection(connstring);
        //        }
        //        else
        //        {
        //            return null;
        //        }

        //        if (conn.State == ConnectionState.Closed)
        //        {
        //            conn.Open();
        //        }
        //        using (cmd = new OleDbCommand(queryxls, conn))
        //        {
        //            da = new OleDbDataAdapter(cmd);
        //            da.Fill(tab);
        //            conn.Close();
        //        }

        //        return tab;
        //    }
        //    catch (Exception e)
        //    {
        //        XtraMessageBox.Show("Ładowanie pliku excel baza pormocji nie powiodło sie", "Excel", MessageBoxButtons.OK, MessageBoxIcon.Information);
        //        throw;

        //    }
        //    finally
        //    {
        //        if (conn.State == ConnectionState.Open)
        //        {
        //            conn.Close();
        //        }
        //    }

        //}


        public DataTable LoadMdbIntoDatabase(string file, string query)
        {
            try
            {

            string connString = "Provider = Microsoft.ACE.OLEDB.12.0; Data Source = " + file + "; Persist Security Info = False;";


            DataTable results = new DataTable();

            using (OleDbConnection conn = new OleDbConnection(connString))
            {
                OleDbCommand cmd = new OleDbCommand(query, conn);

                conn.Open();

                OleDbDataAdapter adapter = new OleDbDataAdapter(cmd);

                adapter.Fill(results);
                conn.Close();
                return results;
            }
            }            
            catch(System.InvalidOperationException)
            {
                XtraMessageBox.Show("", "s", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return null;
            }
            catch(System.Data.OleDb.OleDbException)
            {
              
                return null;
            }

}
