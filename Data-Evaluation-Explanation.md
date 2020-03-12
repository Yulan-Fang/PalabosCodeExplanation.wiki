    Array<T,2> velocity;
    lattice.get(nx/2, ny/2).computeVelocity(velocity);
    pcout << "Velocity in the middle of the lattice: ("
          << velocity[0] << "," << velocity[1] << ")" << endl;
    //--------------//
    pcout << "Velocity norm along a horizontal line: " << endl;
    Box2D line(0, 100, ny/2, ny/2);
    pcout << setprecision(3) << *computeVelocityNorm(*extractSubDomain(lattice, line)) << endl;
    //--------------//
    plb_ofstream ofile("profile.dat");
    ofile << setprecision(3) << *computeVelocityNorm(*extractSubDomain(lattice, line)) << endl;
    //--------------//
    pcout << "Average density in the domain: " << computeAverageDensity(lattice) << endl;
    pcout << "Average energy in the domain: " << computeAverageEnergy(lattice) << endl;
    //--------------//
    Codes from tutorial1_1_4

**Array<T,2> velocity定义了一个两组元素的velocity，通过lattice.get(nx/2, ny/2).computeVelocity(velocity)来计算得出(nx/2, ny/2)，即流域中心点的速度值。**
<br/>
_Array<T,2> velocity_ defined a two-element velocity, by _lattice.get(nx/2, ny/2).computeVelocity(velocity)_ to calculate (nx/2, ny/2), that is the velocity of the center of the domain.


**在Palabos中，输出使用pcout而非cout。**
<br/>
In Palabos, output should not use _cout_ but _pcout_.

**通过Box2D line来定义一条线，随后用pcout << setprecision(3) << \*computeVelocityNorm(\*extractSubDomain(lattice, line)) << endl，以3位数的精度，通过 \*extractSubDomain来计算这条线line的速度向量。**
<br/>
Through _Box2D line_ to define a line, then use _pcout << setprecision(3) << *computeVelocityNorm(*extractSubDomain(lattice, line)) << endl_, with a 3-digit precision, to calculate velocity norm in this line by *extractSubDomain.

**在Palabos，输出文件使用plb_ofstream而非ofstream，以确保并行运行正常。**
<br/>
In Palabos, use _plb_ofstream_ , not _ofstream_ to output file, for normal parallel programing.

**computeAverageDensity(lattice)与computeAverageEnergy(lattice)是Palabos预先就有的功能，计算平均密度和平均能量**
<br/>
_computeAverageDensity(lattice) and computeAverageEnergy(lattice)_ are predefined functionals in Palabos，to calculate average density and energy respectively.