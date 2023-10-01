Welcome to the pickingatexture wiki!
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Drawing.Drawing2D;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace PA4Draft
{
    public partial class PickHatchBrush : Form
    {
        public HatchStyle SelectedHatchStyle;
        public Color SelectedColor;
        public int SelectedOpacity;

        public PickHatchBrush()
        {
            InitializeComponent();
            pickedColor = SystemColors.ButtonFace;
        }

        private void Color_Click(object sender, EventArgs e)
        {
            DialogResult d = colorDialog1.ShowDialog();
            if (d == DialogResult.OK)
                pickedColor = colorDialog1.Color;
            pickedColor = Color.FromArgb((byte)opacity.Value,pickedColor.R,pickedColor.G,pickedColor.B);
            color.BackColor = pickedColor;
        }

        private void Opacity_ValueChanged(object sender, EventArgs e)
        {
            pickedColor = Color.FromArgb((byte)opacity.Value, pickedColor.R, pickedColor.G, pickedColor.B);
            color.BackColor = pickedColor;
        }

        private void ok_Click(object sender, EventArgs e)
        {
            SelectedHatchStyle = (HatchStyle)hatchStyleComboBox.SelectedItem;
            SelectedColor = pickedColor;
            SelectedOpacity = opacity.Value;

            this.DialogResult = DialogResult.OK;
            this.Close();
        }

        private void cancel_Click(object sender, EventArgs e)
        {
            this.DialogResult = DialogResult.Cancel;
            this.Close();
        }

        private void PickHatchBrush_Load(object sender, EventArgs e)
        {
            hatchStyleComboBox.DataSource = Enum.GetValues(typeof(HatchStyle));
        }

        private void hatchStyleComboBox_SelectedIndexChanged(object sender, EventArgs e)
        {

        }

        private void opacity_Scroll(object sender, EventArgs e)
        {

        }
    }
}
