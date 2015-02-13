Данный файл содержит адреса всех Writer и диапазоны данных, которые на них должны храниться. Файл должен располагаться рядом с exe всех Writer и Distributor.

    <?xml version="1.0"?>
    <ArrayOfHashMapRecord xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:xsd="http://www.w3.org/2001/XMLSchema">
        <HashMapRecord Begin="000000000000000000000000" End="7fffffffffffffffffffffff">
            <Save Localhost="10.5.6.52" PortForDistributor="22158" PortForCollector="22148" />
        </HashMapRecord>
        <HashMapRecord Begin="7fffffffffffffffffffffff" End="ffffffffffffffffffffffff">
            <Save Localhost="10.5.6.20" PortForDistributor="22159" PortForCollector="22149" />
        </HashMapRecord>
    </ArrayOfHashMapRecord>