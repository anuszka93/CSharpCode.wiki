private void ImportFile()
        {
            try
            {

                String fName;
                String textLine = string.Empty;
                String[] splitLine;
         
                DialogResult result = new DialogResult();
                openFileDialog1.FileName = "";
                openFileDialog1.FilterIndex = 1;
                openFileDialog1.Filter = "CSV Files(*.csv) | *.csv";
      

                result = openFileDialog1.ShowDialog();
                if (result == DialogResult.OK)
                {

                    test.Rows.Clear();

                    fName = openFileDialog1.FileName;

                    if (System.IO.File.Exists(fName))
                    {
                        System.IO.StreamReader objReader = new System.IO.StreamReader(fName);

                        //do
                        //{
                        //    textLine = objReader.ReadLine();
                        //    if (textLine != "")
                        //    {
                        //        splitLine = textLine.Split(';');
                        //        if (splitLine[0] != "" || splitLine[1] != "")
                        //        {
                        //            test.Rows.Add(splitLine);
                        //        }
                        //    }
                        //} while (objReader.Peek() != -1);              
                        DataTable dt =new  DataTable();
                        dt =readCSV(fName);
                        test.DataSource = dt;

                    }
                    
                }

               // return true;
            }
            catch (Exception ex)
            {
                if (ex.Message.Contains("The process cannot access the file"))
                {
                    MessageBox.Show("The file you are importing is open.", "Import Account", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                }
                else
                {
                    MessageBox.Show(ex.Message);
                }

              //  return false;
            }



        }

        public DataTable readCSV(string filePath)
        {
            var dt = new DataTable();
            // Creating the columns

            //System.IO.StreamReader objReader = new System.IO.StreamReader(fName);

            File.ReadLines(filePath).Take(1)
                .SelectMany(x => x.Split(new[] { ';' }, StringSplitOptions.RemoveEmptyEntries))
                .ToList()
                .ForEach(x => dt.Columns.Add(x.Trim()));

            // Adding the rows
            File.ReadLines(filePath).Skip(1)
                .Select(x => x.Split(';'))
                .ToList()
                .ForEach(line => dt.Rows.Add(line));
            return dt;
        }

        private void button1_Click(object sender, EventArgs e)
        {
            ImportFile();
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
