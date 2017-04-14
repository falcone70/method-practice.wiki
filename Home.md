using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace WindowsFormsApplication2
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
            print("string");
            print((area(256, 71)).ToString());
            print((areaTriangleThree(5,6,7)).ToString());
        }
        
        public void print(string text)
        {
            Console.WriteLine(text);
        }
        public double area(double baseTriangle, double height)
        {
            double areaTriangle = (baseTriangle * height)*.5;
            return areaTriangle;
        }
        public double areaTriangleThree(double one, double two, double three)
        {
            double perimeter = one + two + three;
            double half = perimeter / 2;
            return Math.Sqrt((half) * (half - one) * (half - two) * (half - three));
        }
        
        private void Form1_Load(object sender, EventArgs e)
        {
            print("string");
        }
        public void changeStyle(System.String text, Color background,Color foreground)
        {

            if (label1.BackColor != background)
            {
                label1.BackColor = background;
                label1.ForeColor = foreground;
            }
            else
            {
                label1.BackColor = Color.FromArgb(255, 255, 205);
                label1.ForeColor = Color.FromArgb(0,0,0);
            }
        }
        private void button1_Click(object sender, EventArgs e)
        {
            Color c1 = Color.FromArgb(0, 0, 0);
            Color c2 = Color.FromArgb(255, 255, 205);
            changeStyle("text", c1, c2);
        }
    }
}
