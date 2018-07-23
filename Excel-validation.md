   public void validationOfExcelFile(string path, List<int> listOfIndexStoreGiver, List<int> listOfIndexStoreTaker, 
            DataTable tableOfDAN, DataTable tableOfArticleNr, List<int> listOfIndexAmount, 
            List<int> listOfIndexValidationStoreGiverAndTaker, bool isGenerationType)
        {
            Microsoft.Office.Interop.Excel.Application excel = new Microsoft.Office.Interop.Excel.Application();
            Microsoft.Office.Interop.Excel.Workbook sheet = excel.Workbooks.Open(path);
            Microsoft.Office.Interop.Excel.Worksheet workSheet = excel.ActiveSheet as Microsoft.Office.Interop.Excel.Worksheet;

            Microsoft.Office.Interop.Excel.Range userRange = workSheet.UsedRange;
            userRange.Interior.ColorIndex = 0;
            var countRows = userRange.Rows.Count;
    
            try
            {
                if (isGenerationType)
                {

                    if (list!= null)
                    {
                        for (var i = 0; i < listOfIndexStoreGiver.Count; i++)
                        {
                            workSheet.Cells[list[i] + 2, 1].Cells.Interior.Color = System.Drawing.ColorTranslator.ToOle(System.Drawing.Color.Red);

                        }
                    }
                  
                    if (list != null)
                    {
                        for (var i = 0; i < list.Count; i++)
                        {
                            workSheet.Cells[list[i] + 2, 1].Cells.Interior.Color = System.Drawing.ColorTranslator.ToOle(System.Drawing.Color.Green);
                            workSheet.Cells[list[i] + 2, 2].Cells.Interior.Color = System.Drawing.ColorTranslator.ToOle(System.Drawing.Color.Green);
                        }
                    }

                }
            }

            catch (Exception ex)
            {

                ErrorSource.ReportErrorsEvents("Coś", "validationOfExcelFile", ex.Message);
                DevExpress.XtraEditors.XtraMessageBox.Show("Błąd związany z połączeniem z plikiem excel!", "Dane", MessageBoxButtons.OK, MessageBoxIcon.Error);
            }

            finally
            {
                sheet.Close(true, Type.Missing, Type.Missing);
                excel.Quit();
            }

        }
