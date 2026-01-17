import { Canvas } from '@react-three/fiber'
import { OrbitControls, Stars } from '@react-three/drei'
import { motion } from 'framer-motion'

export default function DigitalCosmos() {
  return (
    <div className="w-full h-screen bg-black text-white overflow-hidden">
      {/* 3D COSMOS BACKGROUND */}
      <Canvas camera={{ position: [0, 0, 5] }}>
        <ambientLight intensity={0.5} />
        <pointLight position={[10, 10, 10]} />
        <Stars radius={100} depth={50} count={8000} factor={4} fade />
        <OrbitControls enableZoom={false} autoRotate autoRotateSpeed={0.3} />
      </Canvas>

      {/* UI OVERLAY */}
      <div className="absolute inset-0 flex flex-col items-center justify-center pointer-events-none">
        <motion.h1
          initial={{ opacity: 0, y: 40 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 1.2 }}
          className="text-5xl md:text-7xl font-bold tracking-widest"
        >
          LIGHT ARCHITECT
        </motion.h1>

        <motion.p
          initial={{ opacity: 0 }}
          animate={{ opacity: 1 }}
          transition={{ delay: 1, duration: 1 }}
          className="mt-4 text-lg md:text-xl opacity-80"
        >
          RECORDS • DIGITAL COSMOS
        </motion.p>

        <motion.div
          initial={{ scale: 0.8, opacity: 0 }}
          animate={{ scale: 1, opacity: 1 }}
          transition={{ delay: 1.8, duration: 0.8 }}
          className="mt-10 px-8 py-3 border border-white rounded-2xl backdrop-blur-xl"
        >
          ENTER THE FREQUENCY
        </motion.div>
      </div>
    </div>
  )
}
