 if (dataToExcel != null && dataToExcel.Rows.Count > 0)
                {
                    ExportSettings.DefaultExportType = ExportType.DataAware;
                    string fileName = new MySource().ShowSaveFileDialog("Microsoft Excel|*.xlsx");

                    if (!string.IsNullOrEmpty(fileName))
                    {
                        gridControlSeal.ExportToXlsx(fileName);
                        XtraMessageBox.Show("Dane zostały pomyślnie wyeksportowane do pliku excel.", "Eksport - excel", MessageBoxButtons.OK, MessageBoxIcon.Information);
                    }
                }
                else
                {
                    XtraMessageBox.Show("Dla podanego parametru nie znaleziono żadnych danych.", "Eksport - excel", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                }